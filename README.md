# kwin-erhai-overlay-patch

Minimal KWin `6.6.7` quilt patch for OnePlus Pad 2 Pro (`erhai` / SM8750, Ubuntu 26.04 LTS KDE Plasma / Wayland) enabling direct hardware ViG overlay (`plane[70]`, `NV12` `BT.709 Limited`) scanout on Qualcomm DPU (`drm/msm`).

## Patch Summary

- `patches/0003-drm-allow-limited-yuv-and-opt-in-sdr-bt1886-overlay.patch` (modifies `src/backends/drm/drm_pipeline.cpp` only):
  1. Skips software `ColorClamp` when hardware `COLOR_RANGE=Limited` is active on the DRM plane.
  2. Adds opt-in environment variable `KWIN_DRM_ALLOW_SDR_BT1886_OVERLAY=1` (default off) to allow SDR BT.709 `BT.1886 -> gamma2.2` overlay passthrough on drivers without DRM `COLOR_PIPELINE`, with `isFuzzyIdentity` tolerance for `applyNightLight` float32 drift.

## Runtime Configuration

```ini
# ~/.config/environment.d/96-kwin-overlay.conf
KWIN_DRM_ALLOW_SDR_BT1886_OVERLAY=1
```

Verified on `kwin-wayland` `4:6.6.7-0ubuntu0.1+erhai1` with kernel `7.4.0-rc2-erhai-daily-261228+` (including DRM `COLOR_ENCODING`/`COLOR_RANGE` support), `mpv --hwdec=vaapi --vo=dmabuf-wayland`, and Firefox `NativeLayerWayland=ON` (`100%` `plane[70]` hit rate, `underrun=0/0`, `-5.6%` to `-31.2%` pure-battery playback power reduction).
