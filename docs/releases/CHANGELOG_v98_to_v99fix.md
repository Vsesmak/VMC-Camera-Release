# VMC 8.8 Changelog (v98 → v99fix)

🌐 **English** | **[Русский (ниже)](#русский)**

**Version:** `VMC 8.8 v99fix` (`versionCode: 66263642`) · Android 10+  
**Date:** November 29, 2026

## English

### Hotfixes Since v99 (v99fix · 66263642)
- **Exposure Compensation & EV Preservation:** Eliminated duplicate `EVSwitcher` EV offset addition when converting `CaptureResult` metadata (`AeMetadata` / `ShotMetadata` vs target `AeShotParams`), and kept manual VMC EV active across stock Camera2 request updates (`ecf` / `hml`).
- **Manual Tonemaps & Denoise Without AutoProfile:** `AutoHighlightPatch` can now load native tonemap curves and denoise settings on top of the bundled `libgcastartup.so` even when `AutoProfile` is OFF; per-lens highlight protection obeys its setting cleanly while external custom `.so` libraries keep their dedicated load path.
- **Chroma Vibrance Single-Tap & Cupertino Off:** Chroma Vibrance toggles OFF in one tap, remembers Natural vs Rich intensity separately, and strictly disables boost (`vib=0.0`) inside Cupertino SmartTone when set to Off.
- **Built-In MediaStore Thumbnail Preview (`DeviceSetup$PhotoPreview`):** Tapping the viewfinder thumbnail queries `MediaStore` and opens the newest JPEG inside VMC's built-in preview viewer with a button to open the external gallery.
- **Deferred HUD Layout & Refined Camera2 Sizing:** HUD layout positioning and collapse/expand defer updates cleanly to the next UI frame; fallback resolution checks `JPEG/YUV` aspect ratios (plus `RAW` in `MAXIMUM_RESOLUTION` mode on RAW-capable cameras) and validates saved sizes against actual mapped rear Camera2 slots.

### Full Changes Included from v99 (v98 → v99)
- **Post-`FinishRaw` `16:9` Crop & EXIF Sync (`0o`):** Native HDR+ / Sabre / `FinishRaw` process full `4:3` RAW before centered `16:9` cropping in `libmakcam_turbojpeg.so` with EXIF dimension sync.
- **Edge-Aware `CA: On` & `AF Auto` Recovery (`0x`, `0p`):** Replaced global radial R/B distortion with `|ΔY|` edge-aware defringing + Camera2 `HIGH_QUALITY` mode; returning to `AF Auto` clears `LENS_FOCUS_DISTANCE` and pulses `CONTROL_AF_TRIGGER`.
- **Custom LUT & Windows Aero / PNG Watermarks (`0r`, `0t`):** Added `LUT` (`/sdcard/LMC8.8/LUT/`, `.cube` & PNG HaldCLUT) and `WM` (`/sdcard/LMC8.8/WATERMARK/`, `Auto Aero`, `Manual Aero+Text`, `Custom PNG`, Overlay vs Docked Frame Below switch, `0–100%` blend sliders) to the `mode` menu.
- **`5.1 Exp` Sabre Preset, HDR Sync & 108 MP HMX (`0n`, `0v`, `0w`, `0q`, `0s`):** Added `5.1 Exp` contrast mode with active Sabre, deterministic top-left HDR drawer sync, lifted bottom controls above the zoom pill, 108 MP Samsung HMX binned detection (~27 MP), per-camera binning isolation, unified burst/ImageReader cap, atomic GPU→CPU rollback, and 16 KB ELF aligned `libmakcam_turbojpeg.so`.

### Verified Scope & Notes
- **Redmi K30 Pro Zoom (`lmipro`):** Verified updating from `v99`, `kHexagon` HDR++ capture (15 requested/delivered/accepted RAW), EV reset (`−2/3 EV` -> `0 EV`), `vib=0.0` in Cupertino Off, and opening the latest JPEG in `DeviceSetup$PhotoPreview`.
- **Xiaomi 14 Ultra (`aurora`, Android 16 / API 36):** Verified updating to `66263642`, 15 RAW Hexagon HDR++ captures, HUD collapse/expand, and crop zoom (`1.0x / 1.2x / 1.5x`; hardware `EnableInsensorZoom=0` and HAL aperture `f/2.0` on VMC's current route remain open for `v100`).
- **Pending:** Full module and high-resolution checks across other devices. To upgrade, install the APK variant matching your existing package ID.

---

## Русский

**Версия:** `VMC 8.8 v99fix` (`versionCode: 66263642`) · Android 10+  
**Дата:** 29 ноября 2026

### Исправления относительно v99 (v99fix · 66263642)
- **Исправление экспокоррекции и защита ручного EV:** устранено повторное добавление ручного сдвига `EVSwitcher` при пересчёте метаданных `CaptureResult` (`AeMetadata` / `ShotMetadata` относительно `AeShotParams`), а штатные обновления запросов Camera2 (`ecf` / `hml`) сохраняют ручную поправку VMC вместо сброса в `0`.
- **Ручные нативные тонмапы и денойз без автокалибратора:** при выключенном `AutoProfile` ручные нативные кривые и шумоподавление работают на комплектной библиотеке `libgcastartup.so`; защита светов учитывает настройку объектива, а внешние библиотеки используют собственный путь загрузки.
- **Chroma Vibrance в одно касание и Cupertino Off:** `Chroma Vibrance` выключается одним нажатием, раздельно запоминает уровень **Natural / Rich**, а в **Cupertino SmartTone** положение **Off** реально отключает эффект (`vib=0.0`).
- **Встроенный просмотр MediaStore по миниатюре (`DeviceSetup$PhotoPreview`):** нажатие на миниатюру открывает свежий снимок внутри VMC с кнопкой вызова внешней галереи.
- **Отложенная раскладка HUD и подбор разрешений Camera2:** перестроение HUD отложено до следующего кадра UI; подбор резервного размера учитывает `JPEG/YUV` (и `RAW` в расширенном режиме на RAW-совместимой камере) и проверяет сохранённый размер по реальным задним слотам Camera2.

### Основные изменения ветки v99 относительно v98
- **Пост-`FinishRaw` кроп `16:9` и EXIF (`0o`):** HDR+/Sabre работают на полном `4:3` RAW до центрированного кропа `16:9` в `libmakcam_turbojpeg.so` и синхронизации EXIF.
- **Краевой дефринжинг `CA: On` и возврат `AF Auto` (`0x`, `0p`):** вместо слепого R/B-сдвига применено краевое подавление ореолов по `|ΔY|` и Camera2 `HIGH_QUALITY`; при возврате в `AF Auto` сбрасывается `LENS_FOCUS_DISTANCE` и запускается `CONTROL_AF_TRIGGER`.
- **LUT и водяные знаки Aero / PNG в меню `mode` (`0r`, `0t`):** `LUT` (`/sdcard/LMC8.8/LUT/`, `.cube` / PNG HaldCLUT) и `WM` (`/sdcard/LMC8.8/WATERMARK/`, `Auto Aero`, `Manual Aero+Text`, `Custom PNG`, переключатель **Поверх фото / Рамка под фото**, прозрачность `0–100%`).
- **Пресет `5.1 Exp` с Sabre, синхронизация HDR-шторки и `108 Мп HMX` (`0n`, `0v`, `0w`, `0q`, `0s`):** режим `5.1 Exp` при активном Sabre, жёсткая синхронизация шторки HDR, подъём нижних кнопок над зумом, учёт `108 Мп Samsung HMX` (~27 Мп), изоляция биннинга по ID камеры, лимит серии/`ImageReader`, атомарный откат GPU→CPU и 16 КБ ELF `libmakcam_turbojpeg.so`.

### Проверенный объём и заметки
- **Redmi K30 Pro Zoom (`lmipro`):** проверены обновление поверх `v99`, съёмка HDR++ на `kHexagon` (15 RAW), сброс `EV` (`−2/3 EV` → `0 EV`), `vib=0.0` при выключенном Vibrance в Cupertino и открытие свежего JPEG из миниатюры.
- **Xiaomi 14 Ultra (`aurora`, Android 16 / API 36):** проверены обновление до `66263642`, съёмка 15 RAW на `kHexagon`, обе схемы сворачивания HUD и кроп-зум `1.0× / 1.2× / 1.5×` *(тег `EnableInsensorZoom=0`, диафрагма в HAL `f/2.0` — открыто для `v100`)*.
- **Ожидают проверки:** остальные устройства, модули и high-res режимы. Для обновления выбирайте APK с тем же идентификатором пакета.
