# VMC 8.8 v99 — Release Notes (EN)

🌐 **English** | **[Русский](RELEASE_NOTES_v99.md)**

**Version:** `VMC 8.8 v99` (`versionCode: 66263641`)  
**Date:** November 29, 2026  

---

## What's New in v99

### 1. Post-`FinishRaw` `16:9` Aspect Crop Fix (`rodin` & All Devices), Edge-Aware `CA: On`, and `AF Auto` Reset
- **Centered Post-`FinishRaw` `16:9` Crop (`0o`):** GCam no longer passes cropped `AeShotParams.crop` bounds into `SabreMerge` / `FinishRaw` (`ech.smali`) on POCO X7 Pro (`rodin`) and other sensors, eliminating the 384 px black left bar, demosaic yellow/green seam, and shadow tone mismatch vs `4:3`. HDR+ & Sabre always merge the full native `4:3` RAW buffer, then `libmakcam_turbojpeg.so` performs a clean centered `16:9` crop right before encoding while `WatermarkHelper` syncs EXIF dimensions. Temporary `rodin` `4096x2304 -> 4096x3072` override removed.
- **Fixed `CA: On` Mode (`0x`):** Removed the unconditional global radial `shiftR / shiftB` channel warp in both the GLES 3.0 shader and CPU path of `makcam_turbojpeg.c`, which previously caused softness and artificial color fringing. Replaced it with an **edge-aware luminance-gradient (`|ΔY|`) chromatic fringe suppressor** targeting purple/green halos strictly along high-contrast edges while leaving smooth colors untouched, paired with Camera2 `COLOR_CORRECTION_ABERRATION_MODE_HIGH_QUALITY` (`Shamim.smali`).
- **Fixed `AF Auto` Recovery (`0p`):** Cycling back to `AF Auto` (`Shamim.UpdateManualFocus(0, 0f)`) clears `LENS_FOCUS_DISTANCE = 0`, pulses `CONTROL_AF_TRIGGER` (`CANCEL -> IDLE`), and restarts passive AF cleanly.

### 2. Custom `.cube` / PNG HaldCLUT LUT & Windows Aero / PNG Watermark in `mode` Drawer
- **`LUT` Toggle in Viewfinder `mode` Menu (`0r`):** Scans `/sdcard/LMC8.8/LUT/` for 1D/3D `.cube` and PNG HaldCLUT tables. First tap or long press opens file selection + a `0–100%` blend strength slider; subsequent taps toggle LUT ON/OFF while remembering file and intensity. Executed via GLES 3.0 3D texture lookup with CPU trilinear fallback.
- **`WM` (Watermark) Toggle in Viewfinder `mode` Menu (`0t`):** Supports 3 modes, a `0–100%` blend opacity slider, and instant ON/OFF toggle:
  1. **`Auto (Aero)`** — Windows Aero frosted strip with multi-pass blur, adaptive dominant frame tinting, auto-contrasted white/dark text, VMC logo, EXIF shot telemetry (`mm / f/ / shutter / ISO`), and timestamp, with a layout switch between **Overlay on Bottom** and **Docked Frame Below Photo** (Xiaomi 14 Ultra canvas extension with mirrored bottom blur).
  2. **`Manual (Aero + Custom Text)`** — Same adaptive Aero strip paired with user-entered text.
  3. **`Custom PNG`** — Composites transparent `.png` signatures from `/sdcard/LMC8.8/WATERMARK/` at **Bottom Left / Bottom Center / Bottom Right** scaled cleanly with `0–100%` opacity and lossless TurboJPEG ICC/EXIF preservation.

### 3. Experimental `5.1 Exp` Sabre Preset, Strict Top-Left HDR Pipeline Sync & Universal Camera2 Resolver
- **Experimental `5.1 Exp` Preset with Sabre (`0n`):** New HUD tonemap choice (`mode = 8`) combining classic `GCam 5.1` contrast (`_ContrastBlack = 1.18`, `_Dehaze = 1.50`), synced 33-point Gamma curve at `0xDBC318`, halo-free sharpening, `-0.33 EV` highlight-protecting bias, and **full active Sabre**. Preserves `AI Dynamic v92` untouched.
- **Strict Top-Left HDR Drawer Synchronization (`0v`):** Selecting **HDR Off / HDR+ / HDR++** deterministically updates `pref_hdrnet_key`, `pref_camera_hdrplus_option_available_key`, and `HdrStatus` so profile/XML state never overrides the user's selected HDR mode.
- **Universal Camera2 Resolver, `108 MP` Samsung HMX `BinningSwitcher`, Non-Overlapping HUD & Audit P1/P2 Fixes (`0k`, `0m`, `0q`, `0s`, `0u`, `0w`):**
  - Raised `xiaomi_controls_layout` (`marginBottom = 72dp`) and `ev_dial_view` (`marginBottom = 110dp`) in `options_menu_container.xml` so `EV / AF / CA / Bin / f/Auto` stay completely clear of the bottom zoom pill.
  - Extended `isUltraHighResSensor()` to recognize **108 MP Samsung HMX** binned arrays (`apollo` / Mi 10 / Redmi Note 10 Pro, ~27 MP `6016×4512`), moved `BinningSwitcher` & `ChromaticSwitcher` inline into XML, isolated binning per active camera ID, updated `9→1 (JPEG)` labeling, 3-state Vibrance (`+V1` / `+V2`), and clear `Profile:` HUD prefix.
  - Enumerates logical + physical Camera2 IDs across standard, `getHighResolutionOutputSizes`, and `MAXIMUM_RESOLUTION` maps; validates imported XML resolutions; disables RAW capture cleanly on Limited/Legacy HALs (`Redmi 13C` / `whyred`); cleans Exynos `_4/_5` AUX slots; unifies burst/ImageReader limits (`capFrameCount` + `maxImageReaderCount`); fixes in-place GPU->CPU tile fallback rollback in `makcam_turbojpeg.c`; aligns `libmakcam_turbojpeg.so` `PT_LOAD` segments to 16 KB; and fixes system Gallery intent launch on Android 11+ (`<queries>`).

---

## Builds & Packages (7 OEM Package IDs)

All 7 obfuscated APKs are signed with a single certificate (`SHA-256: 1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`), 16 KB zip-aligned (`zipalign -c -P 16 4`), and verified (`versionCode: 66263641`):

| APK File | Package ID | Target Devices | SHA-256 |
| :--- | :--- | :--- | :--- |
| `VMC8.8_v99_vmcamera_obf.apk` | `com.google.android.vmcamera` | Primary package (updates existing VMC installs) | `0FE955A2D75F3CA54985142393A393C41CD9147999A5BD6159D28347348EC209` |
| `VMC8.8_v99_snapcam_obf.apk` | `org.codeaurora.snapcam` | Xiaomi, POCO, Redmi, ASUS, Motorola | `FE0632F02C019A2574C1DABC56866C7572E3B6A3189FABF79119D2DA6CB3AC12` |
| `VMC8.8_v99_aweme_obf.apk` | `com.ss.android.ugc.aweme` | Realme, OPPO, OnePlus (ColorOS / RealmeUI AUX) | `3317CF8D0EEE65E3984D175DC05063D39EB963E66743C578855697E26FDDFE5D` |
| `VMC8.8_v99_qcamera3_obf.apk` | `org.codeaurora.qcamera3` | Snapdragon devices whitelisting `qcamera3` | `F579399A249544AA44958B2AF037B712316AF9206827573FFD1BEDF383197C97` |
| `VMC8.8_v99_ruler_obf.apk` | `com.samsung.android.ruler` | Samsung Galaxy (OneUI AUX) | `91D3B01000C9AE41DC692F732C9D4FD434114FEFC8051E0C32A7D8AED9A6C009` |
| `VMC8.8_v99_scan3d_obf.apk` | `com.samsung.android.scan3d` | Samsung Galaxy (alternative AUX ID) | `B5270A8BAFA339ECA0E9068FD5C6BD8E807CF82C06308EC33FCA8F893DF97AAB` |
| `VMC8.8_v99_glens_obf.apk` | `com.google.android.GoogleCameraEng` | Google Pixel & clean AOSP | `D2A839707154C7F7BD3D0F1CD9450D9F3393EEC470F06DED3D4433AB6B5E1270` |
