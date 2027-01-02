# kwin-erhai-overlay-patch

Minimal KWin `6.6.7` quilt patch series for OnePlus Pad 2 Pro (`erhai` / SM8750, Ubuntu 26.04 LTS KDE Plasma / Wayland) enabling direct hardware ViG overlay/underlay (`plane[70]`, `NV12` `BT.709 Limited`) scanout and native zero-modeset Seamless Dynamic Refresh Rate (DRR) scheduling (`120 / 60 / 50 / 48 / 30 Hz`) on Qualcomm DPU (`drm/msm`).

## Patch Summary

1. `patches/0003-drm-allow-limited-yuv-and-opt-in-sdr-bt1886-overlay.patch` (`src/backends/drm/drm_pipeline.cpp`):
   - Skips software `ColorClamp` when hardware `COLOR_RANGE=Limited` is active on the DRM plane.
   - Adds opt-in environment variable `KWIN_DRM_ALLOW_SDR_BT1886_OVERLAY=1` (default off) to allow SDR BT.709 `BT.1886 -> gamma2.2` overlay passthrough on drivers without DRM `COLOR_PIPELINE`, with `isFuzzyIdentity` tolerance for `applyNightLight` float32 drift.
2. `patches/0004-drm-primary-mutable-zpos-underlay.patch` (`src/backends/drm/drm_layer.cpp`):
   - Returns a mid-range zpos (`max(min + 1, min + (max - min) / 2)`, i.e. `127` on SM8750 `[0, 254]`) for mutable-zpos Primary planes so KWin allocates `maxUnderlayCount > 0` for non-fullscreen windowed video underlays.
3. `patches/0005-drm-allow-subpixel-source-rect-and-even-yuv-align.patch` (`src/backends/drm/drm_egl_layer.cpp`, `src/backends/drm/drm_pipeline.cpp`):
   - Gates the fractional `sourceRect()` scanout rejection on `PreferAccuracy`, allowing fractional-scale Wayland clients (e.g., Firefox under `266.67%` display scaling submitting `1919.17578125x1080`) to use hardware overlay/underlay scanout in `PreferEfficiency` mode.
   - Rounds YUV `SRC_X/Y/W/H` to nearest even integers clamped within even buffer bounds before atomic commit to satisfy `drm/msm` DPU 4:2:0 (`NV12`) even-alignment checks (`dpu_plane.c`).
4. `patches/0006-drm-fix-overlay-zorder-inversion.patch` (`src/scene/workspacescene.cpp`, `src/compositor.cpp`):
   - Excludes viewport-covering surfaces from overlay candidacy in `WorkspaceScene::findOverlayCandidates()` so their `deviceRect` is recorded in `occupied`, routing opaque letterboxed `NV12` video underneath fullscreen UI (e.g., Firefox YouTube controls / Quality menu) to hardware underlays (`plane[70]`, `zpos < 127`) instead of overlays above the primary plane.
   - Aborts overlay assignment in `assignOverlays()` if a skipped viewport-covering candidate has any lower overlay candidates after it, preventing Z-order inversion with the primary plane.
   - Adds a post-`prepareDirectScanout()` Z-order guard in `Compositor::composite()` so when any non-cursor overlay above primary falls back to primary, all enabled non-cursor overlays below it (still above primary) are also disabled.
5. `patches/0007-drm-seamless-mode-switch-phase1.patch` (`src/backends/drm/`):
   - Adds `DrmOutput::setSeamlessMode()` atomic `MODE_ID` switch without `DRM_MODE_ATOMIC_ALLOW_MODESET` (zero blackout / zero link retrain), gated by `KWIN_DRM_SEAMLESS_MODE_SWITCH=1` (or automatically enabled by `KWIN_DRM_SEAMLESS_DRR=1`), with `/SeamlessModeTest` D-Bus probe endpoint.
6. `patches/0008-drm-seamless-drr-scheduler.patch` (`src/backends/drm/drm_seamless_drr.{h,cpp}` + minimal hooks):
   - Standalone `DrmSeamlessDrrController` gated by `KWIN_DRM_SEAMLESS_DRR=1` (default off).
   - `InputEventSpy` tiered input boost (`INPUT_MAX` -> `desiredMode`, `TYPING` -> `>= 59000 mHz` without downgrading `INPUT_MAX`).
   - Strict empty-commit filtering + `Region` sub-rect area sum + hardware overlay/underlay occlusion immunity.
   - Implicit `clean_span` video cadence classifier (`23.976/24p -> 48 Hz`, `25p -> 50 Hz` with `24.49 Hz` boundary and 30 s anti-lock, `30p -> 30 Hz`, `50p -> 50 Hz`, `60p -> 60 Hz`) plus `wp_content_frame_rate_v1` reserved entry point.
   - `PROBE_BOOST` (`2.5 s` `desiredMode` re-sampling on gap `> 500 ms`, buffer resize, dominant surface swap, or `multiCommitStreak >= 2` for gapless `30p -> 60p` auto-next-episode).
   - Zero-wakeup `IDLE` (`30 Hz`, all `QTimer` stopped), `org.freedesktop.UPower.PowerProfiles` (`performance` lock), VRR/DPMS/lease yield, and `drrStatus()` D-Bus JSON observability on `/SeamlessModeTest`.
7. `patches/0009-drm-seamless-drr-state-signal.patch` (`src/backends/drm/drm_backend.{h,cpp}`, `src/backends/drm/drm_seamless_drr.{h,cpp}`):
   - Emits a generic, panel-agnostic D-Bus state-transition signal `drrStateChanged(s outputName, a{sv} state)` on `/SeamlessModeTest` (`org.kde.KWin.SeamlessModeTest`, registered with `ExportScriptableSlots | ExportScriptableSignals` only when `KWIN_DRM_SEAMLESS_MODE_SWITCH=1` or `KWIN_DRM_SEAMLESS_DRR=1`).
   - Strictly deduplicated per output via `LastEmittedScene` (`dpmsOn`, `sessionActive`, `reason`, `hasDominantVideo`, `powerProfile`) — zero per-frame traffic and zero wakeups in static `IDLE`.
   - Tracks `Session::activeChanged` (`sessionActive`) across VT switches, emits a clean `REMOVED` (`dpmsOn=false`, `hasDominantVideo=false`) signal on `removeOutput()` / `QObject::destroyed`, and adds `dpmsOn`, `sessionActive`, and `hasDominantVideo` to `drrStatus()` JSON for cold-start/reconnect sync.

8. `patches/0010-drm-seamless-drr-stability-and-signal-rates.patch` (`src/backends/drm/drm_seamless_drr.{h,cpp}`):
   - Eliminates spurious 120 Hz `ProbeBoost` / `dominantVideoId` hijack / `anyContentHold` deadlocks caused by transient or low-rate non-overlay subsurfaces (e.g. Firefox WebRender subtitle/OSD layers) via `hasVideoLikeNonExplicitCadence()` (`>=300 ms` active span, `>=5` contiguous samples, 4-interval span `<=450 ms` / `>=8.9 Hz`), `hadIdleGap` sample reset, `kActiveDominantFreshNs=450 ms`, cadence-weighted dominant scoring, and `dominantContentHold`/`auxContentHold` separation (preserving `30p -> 60p` zero-input autoplay and `48 <-> 50 Hz` guards).
   - Adds committed `currentMHz` and `targetMHz` (`uint32_t` / D-Bus `u`, `0`/`0` on `REMOVED`) to `LastEmittedScene` and `drrStateChanged` `a{sv}` via `committedOutputRefreshMHz()`, and emits from `onSeamlessModeApplied()` so same-reason and post-cooldown transitions converge without atomic-commit-failure desync.
   - Decouples `kDownshiftCooldownNs` (`2000 ms`, kept for video/non-IDLE downshifts) from `Reason::Idle` (`kIdleDownshiftCooldownNs=700 ms`) and tightens desktop hold/grace timers (`kInputMaxHoldNs=900 ms`, `kTypingHoldNs=900 ms`, `kActiveContentTimeoutNs=950 ms`, `kIdleGraceNs=1100 ms`).

9. `patches/0011-drm-seamless-drr-fix-stale-dominant-and-high-rate-ui.patch` (`src/backends/drm/drm_seamless_drr.{h,cpp}`):
   - Unconditionally assigns `st.dominantVideoId = bestDominantId` in `evaluateOutput()` (removing the redundant `Reason::Idle`-only clear) so dropping below dominant-video criteria immediately clears `hasDominantVideo` instead of latching until `kTrackPruneNs` (3.5 s unseen), eliminating sticky `Reason::Hold` and stuck CABC `video` mode.
   - Adds `Reason::ContentActive` (`"CONTENT_ACTIVE"`, appended after `Idle`) for non-dominant active surfaces, caps non-explicit (non-overlay, non-`ContentType::Video`) dominant video cadence at `<= 65.0 Hz` via the 2.0 s `computeCleanSpan` `rateHz`/`medianRateHz` (fail-closed, zero 60p 4-interval jitter flapping), and runs a one-shot max-rate `ProbeBoost` (`probedAtMaxRate`) before promoting non-explicit surfaces seen while `runningBelowDesired` (preventing 60/30 Hz vsync-paced browser WebApp streaming from misclassifying as video).
   - Gates `anyDeferDownshift` on `isDominantVideo` and decouples `hasConfidentVideo` from `bestReason` via `dominantVideoVoted` so higher-rate `CONTENT_ACTIVE` or `TYPING` votes cannot let auxiliary layers hijack `HOLD`.

10. `patches/0012-placement-configurable-osd-y-ratio.patch` (`src/placement.cpp`):
   - Makes vertical On-Screen Display (OSD) placement configurable in `Placement::placeOnScreenDisplay()` via `KWIN_OSD_Y_RATIO` (valid C-locale float in `(0.0, 1.0)`, invalid falls back to upstream `2/3`) and optional `KWIN_OSD_MIN_BOTTOM_MARGIN` (non-negative base-10 integer in logical px, default `24`, invalid/negative falls back to `24`).
   - Preserves verbatim upstream `2/3` behavior when unset/invalid or for non-OSD fallback notifications, guards invalid `area` and non-finite `size`, clamps `rawY` within `[area.top(), max(area.top(), floor(area.top() + area.height() - size.height() - minBottomMargin))]`, and returns pure `QPointF(x, y)` without touching window width/height — eliminating `osd-lower-position` KWin JS script `xdg_toplevel.configure` height-lock clipping on 2-line brightness OSDs.

11. `patches/0013-xdgshell-osd-client-driven-configure-size.patch` (`src/xdgshellwindow.cpp`):
    - Keeps `nextClientSize` at `QSizeF(0, 0)` (not default `QSizeF()`, whose `toSize()` is `(-1, -1)`) in `XdgToplevelWindow::sendRoleConfigure()` when `isOnScreenDisplay()` is true, so KWin sends `xdg_toplevel.configure(0, 0)` per the `xdg-shell` spec and lets `plasmashell` keep client-driven sizing while preserving `setPreferredBufferScale()`, `setPreferredBufferTransform()`, `setPreferredColorDescription()`, `sendConfigureBounds()`, and `m_nextStates`.
    - Eliminates the upstream KWin 6.6.7 race where PowerDevil brightness changes update `Output::colorDescription()` -> `XdgToplevelWindow::doSetPreferredColorDescription()` -> `scheduleConfigure()`, sending a stale non-zero `configure(278, 40)` from an active single-line volume OSD and permanently locking the 2-line brightness OSD at `40.125` logical px with bottom clipping.

## Runtime Configuration (`+erhai10` Production)

```ini
# ~/.config/environment.d/96-kwin-overlay.conf
KWIN_DRM_ALLOW_SDR_BT1886_OVERLAY=1
KWIN_DRM_SEAMLESS_DRR=1
KWIN_OSD_Y_RATIO=0.86
KWIN_OSD_MIN_BOTTOM_MARGIN=24
```

When `KWIN_DRM_SEAMLESS_DRR=1` is enabled, set `cabc_only=1` in `/etc/erhai-auto-dfps.conf` so `erhai-auto-dfps` disables Wayland `kde_output_management_v2` mode switching and retains only XN242 hardware CABC (`ui` / `video` / `off`) linkage.

## Verification

- **Fullscreen (`+erhai1`)**: Verified on `kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai1` with kernel `7.4.0-rc2-erhai-daily-261228+` (`mpv --hwdec=vaapi --vo=dmabuf-wayland` and Firefox `NativeLayerWayland=ON`, `100%` `plane[70]` hit rate, `underrun=0/0`, `-5.6%` to `-31.2%` pure-battery playback power reduction).
- **Windowed & Partially-Occluded Underlay (`+erhai3`)**: Verified on `kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai3` at `3392x2400 @ 266.67%` (`PreferEfficiency`) with Firefox windowed YouTube 1080p playback (`plane[70]` `normalized-zpos=0` NV12 + `plane[46]` `BA24` alpha cutout + `plane[110]` cursor), zero DRM/DPU errors in `dmesg`.
- **Fullscreen UI Overlay Z-Order Fix (`+erhai4`)**: Verified live on `kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai4` (`3392x2400 @ 266.67%`, `/opt/firefox-custom` `NativeLayerWayland=ON`): fullscreen 16:9 + 60 Hz UI popup routes `plane[70]` to Underlay (`zpos=0`) beneath `plane[46]` (`zpos=1`); clean fullscreen retains Overlay (`zpos=1`); zero `dmesg` errors.
- **Native Seamless DRR Pure-Battery A/B Acceptance (`+erhai5`, `v6.6.7-erhai5`)**:
  - Test rig: `pad-linux`, pure battery (`USB=0, WLS=0`, `BL=1085/2047` locked, `cabc_mode=off`, dual `KTZ8868` `PWM2DIG=2047/2047`), 1080p H.264 BT.709 Limited deterministic clips in `/opt/firefox-custom` (`plane[70]` NV12 `19/19` on all video runs), 38 s @ 2 Hz steady-state sampling (`76` samples/run). **Zero underruns (`0/0`) and zero new `dmesg` errors across all 13 runs.**

| Scenario | Fixed 120 Hz (`cabc=off`) | `erhai-auto-dfps` (`cabc=off`) | KWin DRR (`cabc=off`) | Δ vs 120 Hz | Δ vs `dfps` | HW Hz / MDP Clk / `qnm_mdp` `avg_bw` |
| --- | --- | --- | --- | --- | --- | --- |
| Desktop Idle | `2.753 ± 0.526 W` | `1.966 ± 0.352 W` (`60 Hz` stuck) | `1.729 ± 0.608 W` | `-1.024 W (-37.2%)` | `-0.237 W (-12.1%)` | `30.00 Hz` / `575 MHz` / `1.21 GB/s` |
| `23.976p` Fullscreen | `2.959 ± 0.827 W` | `2.055 ± 0.285 W` (`60 Hz`) | `2.141 ± 0.288 W` | `-0.818 W (-27.6%)` | `+0.086 W (+4.2%)*` | `48.11 Hz` (2:2 judder-free) / `417 MHz` / `2.17 GB/s` |
| `30p` Fullscreen | `2.718 ± 0.224 W` | `2.047 ± 0.257 W` (`60 Hz`) | `1.751 ± 0.287 W` | `-0.967 W (-35.6%)` | `-0.296 W (-14.5%)` | `30.00 Hz` / `575 MHz` / `1.36 GB/s` |
| `60p` Fullscreen | `2.730 ± 0.198 W` | — | `2.126 ± 0.376 W` | `-0.604 W (-22.1%)` | — | `60.03 Hz` / `575 MHz` / `2.72 GB/s` |
| `23.976p` + `cabc=video` | — | — | `1.850 ± 0.218 W` | `-1.109 W (-37.5%)` | — | `48.08 Hz` / `417 MHz` / `PWM2DIG=1900` |
| `30p` + `cabc=video` | — | — | `1.719 ± 0.335 W` | `-0.998 W (-36.7%)` | — | `30.00 Hz` / `575 MHz` / `PWM2DIG=1897` |

  *\*Within `±0.29 W` battery-gauge noise; KWin DRR delivers judder-free `48 Hz` (2:2 pulldown), drops MDP clock from `575 -> 417 MHz`, and cuts `qnm_mdp` `avg_bw` by `20%` (`2.72 -> 2.17 GB/s`).*

- **Generic DRR State Signal (`+erhai6`, `v6.6.7-erhai6`)**:
  - Verified live on `pad-linux` (`kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai6`, kernel `7.4.0-rc2-erhai-daily-261231+`, `erhai-auto-dfps` `cabc_only=1` untouched):
    - `gdbus introspect` confirms `drrStateChanged(s outputName, a{sv} state)` signal and `drrStatus()` method on `/SeamlessModeTest`.
    - 15 s static `IDLE` (`29999 mHz`, `timerActive=false`) emitted **0 spurious signals** (`0` wakeups).
    - `uinput` typing (`TYPING`), pointer (`INPUT_MAX`), and idle return (`IDLE`) emitted exact discrete transitions (`hasDominantVideo=false`).
    - Firefox `23.976p` NV12 playback (`plane[70]`, `48068 mHz`) emitted `VIDEO_MATCH` + `hasDominantVideo=true`, held `hasDominantVideo=true` across UI hover (`INPUT_MAX`), and returned `IDLE` + `hasDominantVideo=false` on close (11 discrete transitions across ~16 s, zero per-frame spam).
    - `tuned-adm` `erhai-performance` -> `PROFILE_LOCK` (`powerProfile="performance"`, `119996 mHz`) -> `erhai-balanced` -> `IDLE` (`powerProfile="balanced"`, `29999 mHz`); DPMS off/on emitted `dpmsOn=false (DISABLED)` -> `dpmsOn=true`; `0` new `dmesg` display/audio errors and `0/0` `intf` underruns.
- **DRR Video Stability, Signal Rates & Idle Debounce (`+erhai7`, `v6.6.7-erhai7`)**:
  - Verified live on `pad-linux` (`kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai7`, kernel `7.4.0-rc2-erhai-daily-261231+`, `erhai-cabc-drr` + Rust `org.erhai.refreshrate`):
    - Firefox `24p` non-overlay video (`ov=False, dmg=0.7956`, 32 s continuous): `probeBoostCount` delta `= 0`, `sw_delta = 0`, rock-solid `48068 mHz` (`VIDEO_MATCH`), `0` `HOLD` deadlocks, `erhai-cabc-drr` `cabc_sw_delta = 0` / `helper_errors = 0`.
    - Zero-input `30p -> 60p` autoplay: `29999 mHz (VIDEO_MATCH)` -> `PROBE_BOOST (119996 mHz)` -> `59998 mHz (VIDEO_MATCH)`.
    - `drrStateChanged` emits `uint32` `currentMHz`/`targetMHz` (honest in-flight -> applied convergence in `~17–29 ms`); desktop `120 ms` nudge & `1200 ms` motion return cleanly to `29999 mHz IDLE` in **`920.5 ms` / `924.0 ms`**; static 15 s IDLE `timerActive=false`, `0` signals, `erhai-rr-core` `0` context switches, `erhai-cabc-drr` `0` wakeups.
    - DPMS off->on recovery clean; `dmesg` `0` new display/audio errors; `intf:1/2` underrun `0/0`; PipeWire `erhai-speaker-rotation-input=1.00`.
- **DRR Stale Dominant Clear & High-Rate Browser UI Rejection (`+erhai8`, `v6.6.7-erhai8`)**:
  - Verified live on `pad-linux` (`kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai8`, kernel `7.4.0-rc2-erhai-daily-261231+`, `erhai-cabc-drr` + Rust `org.erhai.refreshrate`; `+erhai7` backed up under `/var/backups/kwin-erhai7-6.6.7/`):
    - Live Firefox Google Gemini WebApp streaming/spinner: `hasDominantVideo=false`, `dominantSurfaceId=0`, `reason=CONTENT_ACTIVE`/`HOLD` at `119996 mHz`, `erhai-cabc-drr` stays `state=UI` / `sysfs_cabc_mode=ui` (`0` false `video` switches, `helper_errors=0`).
    - Real `24p` non-overlay SW video (`mpv --vo=gpu --hwdec=no`, `dominantIsOverlay=false`): `currentMHz=48068`, `dominantRateHz=24.035`, `validRatio=1`, `hasDominantVideo=true`, `reason=VIDEO_MATCH`, `erhai-cabc-drr` `state=VIDEO` / `sysfs_cabc_mode=video`.
    - Post-video return from `48068 mHz` to live Firefox Gemini WebApp: `unprobedNonExplicit` one-shot `PROBE_BOOST` fired (`probeBoostCount: 0 -> 1`, `48068 -> 119996 mHz`), `dominantSurfaceId` cleared immediately to `0` (`hasDominantVideo=false`), and `erhai-cabc-drr` transitioned cleanly `VIDEO_HOLD` -> `UI` (`sysfs_cabc_mode=ui`) after 5 s hold.
    - Fullscreen static idle: `29999 mHz`, `reason=IDLE`, `timerActive=false`, `wakeups` delta `= 0` and `cabc_switches` delta `= 0` over 6 s; `dmesg` `0` new display/audio errors; PipeWire `erhai-speaker-rotation-input=1.00`.
- **Native OSD Vertical Placement (`+erhai9`, `v6.6.7-erhai9`)**:
  - Verified live on `pad-linux` (`kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai9`, 0 new compiler warnings, 2-round independent adversarial review `ACCEPT`; `+erhai8` backed up under `/var/backups/kwin-erhai8-6.6.7/`):
    - `osd-lower-position` KWin JS script disabled (`isScriptLoaded("osd-lower-position") == false`); `kwin_wayland` env confirmed `KWIN_OSD_Y_RATIO=0.86`, `KWIN_OSD_MIN_BOTTOM_MARGIN=24`.
    - Single-line volume OSD first frame (`ADDED`): `x=497, y=716, w=277.875, h=40.125` on `PlacementArea 1272x856` (`85.99%` vertical center, zero jump).
    - Real PowerDevil 2-line brightness OSD (`"内置屏幕"` + bar + percentage): cleanly expanded to `x=497, y=706, w=277.875, h=60` (`85.98%` vertical center, bottom edge `766` with `90 px` clearance above panel); `spectacle` crops confirm crisp rendering with zero bottom clipping both on direct Volume→Brightness transition and post-hide re-show.
    - Rapid continuous 1-line↔2-line switching (`40.125` ↔ `60`, including post-hide re-show) showed zero height lock; PipeWire `erhai-speaker-rotation-input=1.00`; `dmesg` 0 new display/audio errors.
- **OSD Client-Driven Configure Size Fix (`+erhai10`, `v6.6.7-erhai10`)**:
  - Verified live on `pad-linux` (`kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai10`, 0 new compiler warnings, independent adversarial review `ACCEPT`; `+erhai9` backed up under `/var/backups/kwin-erhai9-6.6.7/`):
    - Exact reproducer (Volume OSD open `h=40.125, y=716` -> real PowerDevil `Decrease Screen Brightness` ~350 ms later while still open): immediately expanded to `h=60, y=706` (`+370 ms`) and held `h=60, y=706` with **0 shrinkage** through `+20 ms / +150 ms / +500 ms` until auto-hide (`+1808 ms`).
    - Post-hide (>3 s) cold PowerDevil `Increase Screen Brightness`: first frame (`ADDED`) immediately `h=60, y=706`.
    - Rapid continuous Volume ↔ real PowerDevil Brightness toggling: clean `40.125 (y=716)` ↔ `60 (y=706)` on every transition; all 3 `spectacle` crops confirm complete `"内置屏幕"` + progress bar + `70%`/`75%` rendering with zero bottom clipping.
    - Regression: `KWIN_OSD_Y_RATIO=0.86` / `KWIN_OSD_MIN_BOTTOM_MARGIN=24` active, `osd-lower-position` not loaded, PipeWire `erhai-speaker-rotation-input=1.00`, `erhai-cabc-drr` `kwin_connected=1` / `helper_errors=0`, KWin DRR `totalSeamlessFailures=0`, `dmesg` 0 new display/audio errors.
