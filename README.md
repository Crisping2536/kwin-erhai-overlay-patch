# kwin-erhai-overlay-patch

Minimal KWin `6.6.7` quilt patch series for OnePlus Pad 2 Pro (`erhai` / SM8750, Ubuntu 26.04 LTS KDE Plasma / Wayland) enabling direct hardware ViG overlay and windowed underlay (`plane[70]`, `NV12` `BT.709 Limited`) scanout on Qualcomm DPU (`drm/msm`).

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

## Runtime Configuration

```ini
# ~/.config/environment.d/96-kwin-overlay.conf
KWIN_USE_OVERLAYS=1
KWIN_DRM_ALLOW_SDR_BT1886_OVERLAY=1
```

## Verification

- **Fullscreen (`+erhai1`)**: Verified on `kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai1` with kernel `7.4.0-rc2-erhai-daily-261228+` (`mpv --hwdec=vaapi --vo=dmabuf-wayland` and Firefox `NativeLayerWayland=ON`, `100%` `plane[70]` hit rate, `underrun=0/0`, `-5.6%` to `-31.2%` pure-battery playback power reduction).
- **Windowed & Partially-Occluded Underlay (`+erhai3`)**: Verified on `kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai3` at `3392x2400 @ 266.67%` (`PreferEfficiency`) with Firefox windowed YouTube 1080p playback (both unobstructed and partially occluded by another window): `plane[70]` (`normalized-zpos=0`, `NV12`, `src-pos=1920x1080`, `crtc-pos=2333x1315+43+397`) + `plane[46]` (`normalized-zpos=1`, `BA24` alpha cutout) + `plane[110]` (`normalized-zpos=2`, cursor), zero DRM/DPU errors in `dmesg`, pure-battery power down to `2.271–2.451 W` idle / `2.575–3.374 W` partially occluded at `BL=1085/2047`.
- **Fullscreen UI Overlay Z-Order Fix (`+erhai4`)**: Verified live on `kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai4` (`3392x2400 @ 266.67%`, `/opt/firefox-custom` `NativeLayerWayland=ON`): (1) fullscreen 16:9 + 60 Hz animated UI popup routes `plane[70]` (`NV12`, `3392x1909+0+245`) to `normalized-zpos=0` (hardware Underlay) beneath `plane[46]` (`AR24` alpha cutout, `normalized-zpos=1`) and `plane[110]` cursor (`normalized-zpos=2`); (2) clean fullscreen 16:9 without UI retains `plane[70]` (`NV12`, `normalized-zpos=1`) above `plane[46]` (`AR30`, `normalized-zpos=0`); (3) windowed 16:9 with overlapping UI retains `plane[70]` (`NV12`, `2128x1195+253+573`, `normalized-zpos=0`) beneath `plane[46]` (`AR24`, `normalized-zpos=1`); zero DRM/DPU/Iris errors in `dmesg`.

### Phase 2: Native Seamless DRR Scheduler (`0008-drm-seamless-drr-scheduler.patch`)

- **Opt-in gating**: `KWIN_DRM_SEAMLESS_DRR=1` (default off; automatically enables the Phase 1 seamless mode switch base).
- **Architecture**: Standalone `DrmSeamlessDrrController` (`src/backends/drm/drm_seamless_drr.{h,cpp}`) with minimal hooks in `DrmBackend`, `DrmOutput`, `Compositor`, `SurfaceItem`, and `SurfaceInterface`.
- **Capabilities**:
  - `InputEventSpy` tiered input boost (`INPUT_MAX` -> `desiredMode`, `TYPING` -> `>= 59000 mHz` without downgrading `INPUT_MAX`).
  - Strict empty-commit filtering + `Region` sub-rect area sum + hardware overlay/underlay occlusion immunity.
  - Implicit `clean_span` video cadence classifier (`23.976/24p -> 48 Hz`, `25p -> 50 Hz` with `24.49 Hz` boundary and 30 s anti-lock, `30p -> 30 Hz`, `50p -> 50 Hz`, `60p -> 60 Hz`) plus `wp_content_frame_rate_v1` reserved entry point.
  - `PROBE_BOOST` (`2.5 s` `desiredMode` re-sampling on gap `> 500 ms`, buffer resize, dominant surface swap, or `multiCommitStreak >= 2` for gapless `30p -> 60p` auto-next-episode).
  - Zero-wakeup `IDLE` (`30 Hz`, all `QTimer` stopped), `org.freedesktop.UPower.PowerProfiles` (`performance` lock), VRR/DPMS/lease yield, and `drrStatus()` D-Bus JSON observability on `/SeamlessModeTest`.
- **Verified on `pad-linux` (`4:6.6.7-0ubuntu0.1+erhai5~phase2`)**: 64/64 seamless switches with 0 failures and 0 new `dmesg` errors across 6-rate Underlay/Overlay video, 30 s `25p`, `30p -> 60p` zero-input auto-next-episode, UI control bar, VS Code idle/typing/scroll, `erhai-performance` lock, DPMS, `s2idle`, and default-off regression.
