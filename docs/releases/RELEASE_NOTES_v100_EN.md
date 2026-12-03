# VMC 8.8 v100 — Release Notes (EN)

🌐 **English** | **[Русский](RELEASE_NOTES_v100.md)**

**Version:** `VMC 8.8 v100` (`versionCode: 66263644`)  
**Date:** December 4, 2026

---

## What's New in v100

### 1. Universal Detail Recovery & Unknown-Device Base (`S21 FE` & All OEMs)
- **Removed Built-in Detail/Sharpness Downgrades in `AutoHighlightPatch.java`:** Restored stock GCam 8.8 sharpness and Sabre texture fidelity by stopping `_SharpBig` (`0.50`), `_SharpA` (`0.875`), and `_SabreDetail` (`1.5`) cuts; changed `Auto` denoise defaults to disable forced Wiener smoothing (`-1.0`) and reset `ChromaSmoothing` from `2.00` back to `1.00`. Bumped patched `.so` cache tag to `makcam-v100-*`.
- **Catalog-Wide Noise Model Sanitizer (`ModelDatabase.java`):** Automatically sanitizes negative `B/D` intercepts and extreme single-channel outliers across all `429` bundled noise models in `noise_models.json.gz`, clamps inflated OEM HAL `SENSOR_NOISE_PROFILE` read-noise offsets in `buildPairsFromHardwareSample()`, and adds quality-aware scoring to prefer clean non-negative models.
- **Samsung S21 FE (`SM-G990*` / `r9q`) Support & `isExynos()` Fix:** Added sensor token matching for `IMX555` (`#450/451`), `HI847` (`#448`), `IMX258` (`#207`), and `IMX616` (`#452/453`), and removed `sm-s9*` false positives from `DeviceSetup.isExynos()` so Snapdragon S22/S23/S24 flagships are never misidentified as Exynos.
- **7.5 MP+ Telephoto Sabre Threshold & Profile Isolation:** Lowered `sabreSafe` threshold from `8.0f` to `7.5f` MP (enabling Sabre on `3264×2448 = 7.99 MP` 3x telephoto modules) and stripped K30-Pro-tuned `lib_sharp_*`, `lib_sabre_detail_*`, `pref_noise_modeler_manual_*`, `pref_awb_*`, and `pref_operation_mode_normal_key*` keys when applying profiles on `!isLmipro()` devices.

### 2. Clean `AutoCalibrator: OFF` Behavior & Redmi K30 Pro Zoom (`lmipro`) Calibration
- **Closed `AutoCalibrator: OFF` Leaks:** `DeviceSetup.enhanceSystemColorMatrix()`, `AutoHighlightPatch.load()`, and `HdrStatus.useWideMergeFallback()` now respect `autoCalibratorEnabled() == false` instead of altering vibrance, highlights, or wide merge behind manual XML settings.
- **Redmi K30 Pro Zoom Calibration:**
  - Repaired `LMIPRO IMX686` (`#204`) negative `B` intercepts in `noise_models.json.gz`, switched `Tele 3x` (`S5K3M5`) and `Wide 0.6x` (`OV13B10`) defaults across `ai.xml`, `classic.xml`, `film.xml`, `ai_gc51.xml`, and `Auto` to clean non-negative models (`#329 OnePlus8Pro S5K3M5 3`, `#399 RedmiNote10S OV13B10 1`, `#276 GC02M1`), set Main AWB to `19` (`Sony IMX686`), enabled `pref_sabre_key_wide=1`, eased the lower toe of `lib_user_curve_key_*`, and removed the forced `merge=0, Sabre=false` fallback on `lmipro` wide `ID 3`.

### 3. Universal Tap-to-Cycle Variable Aperture (`ApertureSwitcher`)
- **Dynamic Per-Sensor Hardware Support:** Queries `CameraCharacteristics.LENS_INFO_AVAILABLE_APERTURES` dynamically via `DeviceSetup.getAvailableApertures(cameraId)` (with `aurora` 9-stop `{1.63..4.0}` fallback).
- **Tap Cycle:** `Auto (f/Auto)` → `Default (f/Def)` → widest → intermediate 1 → intermediate 2 → narrowest → `Auto`.
- Long-press shows a slider across all physical f-stops supported by the active sensor; removed `"0".equals(id)` hardcoding in `HdrStatus.applyDistortion()`. Note for Xiaomi 14 Ultra (`aurora`): dedicated physical aperture actuation via Pro-session routing is deferred to **`v101`**.

### 4. Single-Pass TurboJPEG + ACES/AgX, EV, UI & Compatibility Queue (`v100`)
- **Single-Pass RGB/YUV Encoding, NEON & ACES/AgX:** Eliminated double/triple JPEG recompression (`Q=97` default), added vectorized NEON Rec.709 color path plus **`ACES`** (AMPAS / Krzysztof Narkowicz, Apache-2.0) and **`AgX`** (Troy Sobotka, MIT) tonemaps via GLES 3.0 & NEON, and split burst history into `shots_history.json` + concise `last_shot.txt`.
- **`LibPatcher` Decimal-String Hex Guard (Black-Frame Fix):** Added `DeviceSetup.isValidHexPatch()` guards in `LibPatcher.setValueHex` / `setValueHexToo` plus `clearStalePatchedLibsOnUpdate()`, preventing XML decimal floats such as `0.28`/`1.08` from overwriting ARM64 `FMOV` instructions and causing solid black images (verified with `MakCam_X14Ultra_Dynamic_v1.xml`).
- **EV `0.0`, Switchers & GCam `9.x` Gamut Sync:** Unified `0.0 EV` baseline (`0z`), preserved `HDRNet`, isolated `LibPatcher` per camera (`libpatched_jni_<camId>.so`), and fixed `GCam 9.x` tonemap presets with `P3/sRGB` gamut sync (`0ad #1-#5`).
- **HUD, Cut Display, Gallery & Android 10+ Stability:** Sensor-driven dual-corner HUD rotation with `±30°` hysteresis, configurable `Cut Display` viewfinder vertical offset (`0 / 56 / 76 / 96 dp`), bottom-left controls bar `MarginStart` + `viewfinder_frame` layout listener + dynamic zoom spacing (fixing sidebar overlap), 1-tap `FileProvider` MIUI gallery launch with `IMG_` prefix (`0ac`/`0ah`), `camera.gpu_sampled_image = false` default, and Android 10 SDK 29 / Vivo / Galaxy A56 crash fixes (`0ae`).

---

## Verified Builds & Packages (7 OEM Package IDs)

All 7 R8-obfuscated APKs are signed with the same certificate (`SHA-256: 1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`), 16 KB page-aligned (`zipalign -c -P 16 4`), `339,000,328` bytes each (`versionCode: 66263644`):

| APK File | Package ID | Target Devices | SHA-256 |
| :--- | :--- | :--- | :--- |
| `VMC8.8_v100_obf.apk` | `com.google.android.vmcamera` | Primary package (updates existing VMC installs) | `F61B0909C09934D6510BA92866580EB0E286AA7CBF1744EC922AA426D39642BD` |
| `VMC8.8_v100_snapcam_obf.apk` | `org.codeaurora.snapcam` | Xiaomi, POCO, Redmi, ASUS, Motorola | `E5E7335A0AFC870D3CF49CEF96F8DA1CFED89FCB89A4D854DA18D47B7BE330D5` |
| `VMC8.8_v100_aweme_obf.apk` | `com.ss.android.ugc.aweme` | Realme, OPPO, OnePlus (ColorOS / RealmeUI AUX) | `D3042598E73FEE669AB8ECDE70427EA88558F02542BB58A8DE11E6D96EDD141E` |
| `VMC8.8_v100_qcamera3_obf.apk` | `org.codeaurora.qcamera3` | Snapdragon devices whitelisting `qcamera3` | `45073CFD6BFD581E439F2E76198140F703F9F84D66E66691BBACF6AA73E56969` |
| `VMC8.8_v100_ruler_obf.apk` | `com.samsung.android.ruler` | Samsung Galaxy (OneUI AUX) | `936C0C310F2F755995DF006E87EFCE23F84C49C355E20E0A77A9FC10C8F5375A` |
| `VMC8.8_v100_scan3d_obf.apk` | `com.samsung.android.scan3d` | Samsung Galaxy (alternative AUX ID) | `63C0E31AF118538E82655785A2E7E35977B5B628582B8CCECCC96BE4F1446E46` |
| `VMC8.8_v100_glens_obf.apk` | `com.google.android.GoogleCameraEng` | Google Pixel & clean AOSP | `3E2AF953F3BAA306A2F57005E12359A069A0C4DCB1210B3BA0FBA995B1BC8AD4` |
