# VMC 8.8 v99fix — Release Notes (EN)

🌐 **English** | **[Русский](RELEASE_NOTES_v99fix.md)**

**Version:** `VMC 8.8 v99fix` (`versionCode: 66263642`)  
**Date:** November 29, 2026  

---

## What's New in v99fix

### 1. Negative EV Compensation Fix, Manual Tonemap Unlock & Chroma Vibrance Fix
- **Fixed Double-Counted EV Compensation & Stock AE Override:** Eliminated duplicate addition of manual `EVSwitcher` exposure compensation when converting `CaptureResult` metadata (`AeMetadata` / `ShotMetadata` vs target `AeShotParams`), and updated stock Camera2 request paths (`ecf` / `hml`) to preserve the manual VMC EV offset instead of resetting back to `0`.
- **Manual Native Tonemaps & Denoise Without AutoProfile:** `AutoHighlightPatch` now runs cleanly with `AutoProfile` turned off when using the bundled `libgcastartup.so` for manual native tonemap curves and denoise presets; highlight protection obeys its per-lens toggle cleanly, while external custom `.so` libraries keep their separate load path.
- **Fixed Chroma Vibrance & Cupertino Toggle Logic:** Chroma Vibrance now toggles **Off** with a single tap, remembers **Natural / Rich** strength separately, and properly disables saturation boost (`vib = 0.0`) inside **Cupertino SmartTone** when switched Off.

### 2. Built-In MediaStore Photo Preview, Deferred HUD Layout & Safer Camera2 Sizing
- **Instant Viewfinder Thumbnail Preview (`DeviceSetup$PhotoPreview`):** Tapping the viewfinder thumbnail now queries `MediaStore` and opens the freshly captured JPEG cleanly inside VMC's built-in preview viewer, with a direct action button to launch the external system gallery (solving cases where OEM galleries launched older videos or cached items).
- **Zero-Flood Deferred HUD Layout:** Viewfinder HUD positioning and collapsing (`HDR++` quick-collapse + stock options drawer sync) now defer layout updates cleanly to the next UI frame, eliminating repetitive `requestLayout()` passes during live capture.
- **Refined Camera2 Fallback & Slot Validation:** Fallback `4:3` size selection now intersects `JPEG` and `YUV` aspect ratios cleanly (and checks `RAW` compatibility in `MAXIMUM_RESOLUTION` mode on RAW-capable sensors), validating saved sizes against actual mapped rear Camera2 slots.

### 3. Includes Full VMC 8.8 v99 Upgrade (`0o`–`0x` vs v98)
- **Post-`FinishRaw` `16:9` Aspect Crop & EXIF Sync:** HDR+ / Sabre / `FinishRaw` always merge on the full native `4:3` RAW buffer (eliminating left-edge bands and shadow tone shifts), then `libmakcam_turbojpeg.so` performs centered `16:9` cropping with synced EXIF dimensions.
- **Edge-Aware `CA: On` Defringing & `AF Auto` Recovery:** Removed blind global radial R/B distortion in favor of `|ΔY|` luminance-edge chromatic fringe suppression + Camera2 `HIGH_QUALITY` aberration mode; returning to `AF Auto` resets `LENS_FOCUS_DISTANCE = 0` and pulses `CONTROL_AF_TRIGGER`.
- **Custom `.cube` / PNG HaldCLUT LUT & Windows Aero / PNG Watermarks (`mode` menu):** Added `LUT` (`/sdcard/LMC8.8/LUT/`) and `WM` (`/sdcard/LMC8.8/WATERMARK/`) buttons with `0–100%` blend sliders, instant toggle, `Auto Aero` (with **Overlay on Bottom** vs **Docked Frame Below Photo** switch), `Manual Aero + Text`, and `Custom PNG` bottom anchors, plus lossless ICC/EXIF preservation.
- **`5.1 Exp` Sabre Preset, HUD & 108 MP HMX / P1 Hardening:** Added `5.1 Exp` contrast mode (`_ContrastBlack`, `_Dehaze`, 33-pt Gamma with active Sabre), deterministic top-left HDR drawer sync, lifted bottom controls (`72dp`/`110dp`) clear of the zoom bar, 108 MP Samsung HMX binned detection (`~27 MP`), per-camera binning isolation, unified burst/ImageReader ceiling, atomic GPU→CPU rollback, and 16 KB ELF aligned `libmakcam_turbojpeg.so`.

---

## Verified Scope & Open Field Checks
- **Redmi K30 Pro Zoom (`lmipro`):** Verified in-place upgrade over `v99`, Hexagon `kHexagon` HDR++ capture (15 requested/delivered/accepted RAW frames), negative EV reset (`−2/3 EV` -> `0 EV`), one-tap Chroma Vibrance disable in Cupertino (`vib=0.0`), and opening the latest captured JPEG from the thumbnail inside `DeviceSetup$PhotoPreview`.
- **Xiaomi 14 Ultra (`aurora`, Android 16 / API 36):** Verified upgrade to `66263642`, 15 RAW Hexagon HDR++ captures, HUD collapse/expand flows, and `1.0x / 1.2x / 1.5x` crop magnification (note: on VMC's current Camera2 route `EnableInsensorZoom` stays `0` and HAL aperture reports `f/2.0`, so hardware ISZ & mechanical aperture routing remain under investigation for `v100`).
- **Pending:** Full multi-lens & high-resolution sensor checks on additional devices (`rodin` `16:9` / `AF Auto`, 108 MP `apollo` / HMX, Exynos `a56x`, `Redmi 13C`, `whyred`).

---

## Builds & Packages (7 OEM Package IDs)

All 7 APKs are signed with a single certificate (`SHA-256: 1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`), 16 KB page-aligned (`zipalign -c -P 16 4`), and verified (`versionCode: 66263642`):

| APK File | Package ID | Target Devices | SHA-256 |
| :--- | :--- | :--- | :--- |
| `VMC8.8_v99fix_obf.apk` | `com.google.android.vmcamera` | Primary package (updates existing VMC installs) | `4FEEB8E7601331721811EEDD703B6E5DFC8DD6BF049718649E67B05E1C97B6FE` |
| `VMC8.8_v99fix_snapcam_obf.apk` | `org.codeaurora.snapcam` | Xiaomi, POCO, Redmi, ASUS, Motorola | `055A9988CA4AF0240DB650509BF6D42D2C37A3023C9D3927D1466A94528D76DE` |
| `VMC8.8_v99fix_aweme_obf.apk` | `com.ss.android.ugc.aweme` | Realme, OPPO, OnePlus (ColorOS / RealmeUI AUX) | `D49A9B76BE6F7D6A5023A2E6C1D89C8D310B1662A78D67D54A19FFF2B41228C8` |
| `VMC8.8_v99fix_qcamera3_obf.apk` | `org.codeaurora.qcamera3` | Snapdragon devices whitelisting `qcamera3` | `44261DFBDF0D9F033E06316B4367433DB6C61E77C1714E032E40D3D7B0EC0EEB` |
| `VMC8.8_v99fix_ruler_obf.apk` | `com.samsung.android.ruler` | Samsung Galaxy (OneUI AUX) | `A3D1811A167368BEB2C2329CFDB616BF13980EC13DFD99BEE09A6A7A96ECFF8F` |
| `VMC8.8_v99fix_scan3d_obf.apk` | `com.samsung.android.scan3d` | Samsung Galaxy (alternative AUX ID) | `45928431D3D38B55F6681FDFE5A6F5400F08C89C43CE103BF09422A313900BF7` |
| `VMC8.8_v99fix_glens_obf.apk` | `com.google.android.GoogleCameraEng` | Google Pixel & clean AOSP | `5FC6055E2E35469803CA7502AAAAA167D2795B3CED4332F2DDA4D228149A0ABB` |
