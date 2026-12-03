# Changelog: VMC 8.8 v99fix2 → v100 (EN)

- **Version:** `66263643` (`v99fix2`) → `66263644` (`v100`)
- **Universal AutoCalibrator & Detail Preservation (`ModelDatabase`, `AutoHighlightPatch`, `DeviceSetup`):**
  - Added vector sanitization across all `429` catalog noise models (`ModelDatabase.sanitizeNoiseVector()`) eliminating negative `B/D` intercepts and extreme per-channel spikes, plus `buildPairsFromHardwareSample()` read-noise ceiling clamping.
  - Removed built-in softening overrides in `AutoHighlightPatch.java` (`_SharpBig 0.50`, `_SharpA 0.875`, `_SabreDetail 1.5`, forced `0.50` Wiener smoothing, and `2.0` chroma smoothing in `Auto`), bumping native cache tags to `makcam-v100-*`.
  - Isolated `ai.xml` K30-Pro LibPatcher/AWB/OpMode keys on `!isLmipro()`, lowered `sabreSafe` threshold from `8.0f` to `7.5f` MP, and removed false `sm-s9*` Exynos classification on Snapdragon flagships.
  - Added hardware token support for Samsung S21 FE (`r9q` / `SM-G990*`: `IMX555`, `HI847`, `IMX258`, `IMX616`).
- **Redmi K30 Pro Zoom (`lmipro`) & True `AutoCalibrator: OFF` Control:**
  - Fixed `enhanceSystemColorMatrix()`, `AutoHighlightPatch.load()`, and `HdrStatus.useWideMergeFallback()` to honor `autoCalibratorEnabled() == false`.
  - Fixed `#204 IMX686` negative intercepts, assigned clean positive models (`#204`, `#329 S5K3M5`, `#399 OV13B10`, `#276 GC02M1`), set Main `AWB=19`, enabled `pref_sabre_key_wide=1`, eased the shadow toe on `lib_user_curve_key_*`, and removed blurry LibPatcher overrides from `ai.xml`, `classic.xml`, `film.xml`, and `ai_gc51.xml`.
- **Universal Tap Variable Aperture (`ApertureSwitcher` + `DeviceSetup` + `HdrStatus`):**
  - Dynamic `LENS_INFO_AVAILABLE_APERTURES` lookup (with 9-stop `{1.63..4.0}` fallback on `aurora`), tap cycle `f/Auto → f/Def → widest → intermediate 1 → intermediate 2 → narrowest → f/Auto`, long-press per-module slider, and multi-camera support in `applyDistortion()` (dedicated `aurora` Pro-session hardware aperture routing deferred to `v101`).
- **TurboJPEG / ACES & AgX / HUD / UI / Android 10 Queue:**
  - Single-pass RGB/YUV -> JPEG encoding (`Q=97`), NEON Rec.709 path, `ACES` & `AgX` tonemaps (GLES 3.0 + NEON), `shots_history.json` + `last_shot.txt`.
  - Added `DeviceSetup.isValidHexPatch()` + `clearStalePatchedLibsOnUpdate()` guards in `LibPatcher` (prevents black images on XML decimal float values like `0.28`/`1.08`).
  - Sensor-driven HUD rotation (±30° hysteresis), configurable `Cut Display` offset (`0 / 56 / 76 / 96 dp`), bottom-left HUD `MarginStart` + `viewfinder_frame` alignment (fixes black-sidebar overlap) & dynamic zoom spacing, `0.0 EV` default + `clampAeOffset`, `HDRNet` / `GCam 9.x` gamut sync, 1-tap `FileProvider` MIUI gallery, `camera.gpu_sampled_image = false`, `IMG_` prefix, and SDK 29 / `a56x` / `PD2464` fixes.
