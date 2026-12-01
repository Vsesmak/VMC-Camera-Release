# VMC 8.8 v99fix2 — Release Notes (EN)

🌐 **English** | **[Русский](RELEASE_NOTES_v99fix2.md)**

**Version:** `VMC 8.8 v99fix2` (`versionCode: 66263643`)  
**Date:** December 1, 2026

---

## What's New in v99fix2

### 1. Output Photo Filename Fix, Full Camera2 HAL Diagnostics & UI Visibility
- **Fixed Triple Photo Version Suffix (`v92_v99_v92` -> `v99_v92`):** Resolved `DeviceSetup.initialize()`, `photoSuffix()`, and `formatPhotoFilename()` so `v99fix*` builds preserve `v99` in `Auto` mode and no longer duplicate trailing config version tags (`Dynamic v92_v99_v92` -> `Dynamic v99_v92`, `Auto v99_v92`, `ClassicStyle Dynamic v99_v92`, `GCam5.1 FilmStyle v99_v92`).
- **Fixed Missing LUT & Watermark UI Buttons (`classes4.dex` Packaging + HUD Drawer):** Fixed `package_v31.py` omitting `classes4.dex`, finally shipping `LutSwitcher` (`LUT`) and `WatermarkSwitcher` (`WM`) inside `OpenButtonListRight` (plus `EVSwitcher.applyOffset`), and added direct quick-access `LUT` and `WM` pills inside the left VMC HUD drawer with synced live status.
- **Full Camera2 HAL Dump in `setup.json`:** `DeviceSetup.describe()` now exports `hardwareLevel`, `pixelArraySize`, `rawSizes`, `jpegSizes` (including `highResolution`), `maxResolutionRawSizes`, `maxResolutionJpegSizes` (API 31+), and `supportsIszKey` per camera module — making `/sdcard/LMC8.8/CurrentSetup/setup.json` sufficient for full remote HAL and 108 MP / 200 MP diagnostics without ADB.

### 2. Galaxy A56 (`a56x`) Viewfinder Crash Fix & Vivo (`PD2464`) Guards
- **Fixed Galaxy A56 (`SM-A566E`, Exynos `s5e8855`, Android 17) Startup `NullPointerException` (`kpo.<init>`):** Guarded `cgv.smali`, `kpo.smali`, and `gls.smali` when `GetC2api() == 0` / non-RAW `LIMITED` paths omit `Lgml.c` (`RAW_WIDE`), preventing the stream map reset to empty `Lmyz.a` and falling back cleanly to `VIEWFINDER + YUV_LARGE` (`SurfaceView`).
- **Vivo V2464A (`PD2464`) Stability Guards:** Added `DeviceSetup.safeGetCharacteristics()` fallback in `th.smali` to survive transient `CAMERA_DISCONNECTED (2)` errors using cached characteristics, and guarded optional `CutoutBar` / `FrontLensIndicatorOverlay` / `social_*_stub` lookups in `gwr.smali` + `jew.smali` against `NullPointerException`.

### 3. EV Clamping, Manual Denoise Unlock, Layout & 108 MP HMX Binning
- **Consistent `EV` Range Clamping & Manual Denoise:** `Shamim.GetAeCompension()` now clamps via `HdrStatus.clampAeOffset()` to the sensor's real `CONTROL_AE_COMPENSATION_RANGE`; `DeviceSetup.useBundledNativePatches()` only yields to external libraries when a custom `.so` (`pref_libs* != 0`) is actually configured, allowing manual `Denoise` & `Tonemap` (`5.1`, `Cupertino`, `exp51`) on bundled `libgcastartup.so` even with `AutoProfile` turned off.
- **Dynamic Bottom Controls Margin & Dialog Refinements:** `xiaomi_controls_layout` (`EV` / `AF Auto` / `CA`) and `ev_dial_view` dynamically track the `zoom_ui` / `zoom_toggle_ui` to viewfinder-edge gap in Portrait (`Badge.placeXiaomiControls`), `Chroma Vibrance` radio options visually dim when toggled Off, `ChromaticSwitcher` help text accurately describes edge-aware defringing, `IMX686` sensor labels in HUD/i18n are universal across all sensors (`287` localized strings × 23 locales), and `BinningSwitcher` adapts resolution descriptions when HAL outputs ~27 MP binned HMX streams.

### 4. Connected Native Engines & Production ISZ + Green `1.2x` / `1.5x` Border
- **Activated Bundled Native / ML Libraries:** Wired non-destructive per-session `HtpPhotoAnalyzer` background runtime telemetry (`libonnxruntime*.so` + `libQnn*.so` -> `setup.json`), `TfLiteBridge` + `libQnnGpu.so` hardware discovery into `device_hardware_profile.json`, `NativeYuvDecoder` (`jp.co.cyberagent.android.gpuimage.GPUImageNativeLibrary` -> `libyuv-decoder.so`), and added `org.brotli.wrapper.dec.DecoderJNI` binding `libbrotli.so`.
- **Production `aurora` ISZ Request + HAL-Confirmed Green Zoom Borders:** Promoted `EnableInsensorZoom` session/request wiring in `HdrStatus` out of debug-probe gating for supported rear sensors and added live HAL-confirmed green borders (`#79ED93` stroke) around the `1.2×` (`zoom_toggle_wide`) and `1.5×` (`zoom_toggle_tele`) buttons in `LensControl` strictly when `TotalCaptureResult` confirms `EnableInsensorZoom == 1`.

---

## Verified Builds & Packages (7 OEM Package IDs)

All 7 R8-obfuscated APKs are signed with the same certificate (`SHA-256: 1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`), 16 KB page-aligned (`zipalign -c -P 16 4`), and verified (`versionCode: 66263643`):

| APK File | Package ID | Target Devices | SHA-256 |
| :--- | :--- | :--- | :--- |
| `VMC8.8_v99fix2_obf.apk` | `com.google.android.vmcamera` | Primary package (updates existing VMC installs) | `67ABA23F4B11F4AE01F59A673BBCE4504BB5D04E0CA3169243C6055A8A5046C8` |
| `VMC8.8_v99fix2_snapcam_obf.apk` | `org.codeaurora.snapcam` | Xiaomi, POCO, Redmi, ASUS, Motorola | `BA08F806D8F1454751DCDE1D004FA9A21C2433766227CDE61D73C5B425841B10` |
| `VMC8.8_v99fix2_aweme_obf.apk` | `com.ss.android.ugc.aweme` | Realme, OPPO, OnePlus (ColorOS / RealmeUI AUX) | `A228CC1A50C3AA6E0560AF658E87C2C2809535CF6637A9EAB90BF9BF8807EA90` |
| `VMC8.8_v99fix2_qcamera3_obf.apk` | `org.codeaurora.qcamera3` | Snapdragon devices whitelisting `qcamera3` | `60038394B4DB4EADE063B9B07F72CE2FF3EB61A2CA15C70B90C04FDAD2510554` |
| `VMC8.8_v99fix2_ruler_obf.apk` | `com.samsung.android.ruler` | Samsung Galaxy (OneUI AUX) | `4EC5DE28C79D39F86C4DADA2CC3ABBE76636F962DC0D1C8EB0A484B24BFF6923` |
| `VMC8.8_v99fix2_scan3d_obf.apk` | `com.samsung.android.scan3d` | Samsung Galaxy (alternative AUX ID) | `AE5CA288EBA3B2ACB01705C2AC8CA0A18EA51E8F8C80A03185FE7A54A7DF385D` |
| `VMC8.8_v99fix2_glens_obf.apk` | `com.google.android.GoogleCameraEng` | Google Pixel & clean AOSP | `6F13D4DD71549B085E85A73C33D078C5A2C928DA0E70EAB065949533B7622EB3` |
