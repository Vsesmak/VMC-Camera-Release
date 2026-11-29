# VMC 8.8 v99 — Release Notes (RU)

🌐 **[English](RELEASE_NOTES_v99_EN.md)** | **Русский**

**Версия:** `VMC 8.8 v99` (`versionCode: 66263641`)  
**Дата:** 29 ноября 2026  

---

## Что нового в v99

### 1. Исправление `16:9` кропа RAW (`rodin` и все устройства), фикс `CA: On` и `AF Auto`
- **Пост-`FinishRaw` кроп `16:9` без чёрной полосы и сдвига цвета (`0o`):** на POCO X7 Pro (`rodin`) и прочих сенсорах GCam больше не передаёт урезанный `AeShotParams.crop` в `SabreMerge` / `FinishRaw` (`ech.smali`), исключая 384-пиксельную чёрную полосу слева, жёлто-зелёную кайму демозаика и уход тона в тенях относительно `4:3`. Конвейер HDR+ и Sabre всегда работает на полном нативном `4:3` кадре, после чего `libmakcam_turbojpeg.so` выполняет центрированный кроп `16:9` перед финальным JPEG (`WatermarkHelper` синхронизирует EXIF-габариты). Временная блокировка `4096x2304 -> 4096x3072` для `rodin` снята.
- **Исправление режима `CA: On` (`0x`):** удалён слепой глобальный радиальный сдвиг `shiftR / shiftB` в GLES 3.0 шейдере и CPU-ветке `makcam_turbojpeg.c`, который вызывал мыло и искусственные цветные ореолы на современных объективах. Взамен внедрён краевой дефринжинг (`|ΔY|` градиент по яркостным границам), убирающий фиолетовые и зелёные каёмки строго на контрастных перепадах без потери цвета на гладких текстурах, а в Camera2 (`Shamim.smali`) при `CA: On` выставляется `COLOR_CORRECTION_ABERRATION_MODE_HIGH_QUALITY`.
- **Возврат автофокуса `AF Auto` (`0p`):** при переключении обратно с `Macro / Infinity / MF` на `AF Auto` (`Shamim.UpdateManualFocus(0, 0f)`) принудительно очищается `LENS_FOCUS_DISTANCE = 0`, подаётся импульс `CONTROL_AF_TRIGGER` (`CANCEL -> IDLE`) и перезапускается пассивный цикл AF.

### 2. Пользовательские `.cube` / PNG LUT и водяной знак Windows Aero / PNG в меню `mode`
- **Кнопка `LUT` в шторке `mode` (`0r`):** сканирует `/sdcard/LMC8.8/LUT/` (поддержка `.cube` 1D и 3D, а также PNG HaldCLUT). Первое нажатие или долгое удержание открывает диалог выбора файла и ползунок интенсивности `0–100%`; повторное касание мгновенно отключает/включает LUT с сохранением выбранного файла и силы эффекта. Обработка выполняется 3D-текстурой в GLES 3.0 или трилинейной интерполяцией на CPU.
- **Кнопка `WM` (Водяной знак) в шторке `mode` (`0t`):** поддерживает 3 режима с ползунком прозрачности/наложения `0–100%` и мгновенным переключением вкл/выкл:
  1. **`Auto (Aero)`** — матовая стеклянная полоса в стиле Windows Aero с многопроходным размытием и тонированием под доминирующий цвет кадра, автоконтрастным текстом (белый/тёмный), логотипом VMC, параметрами съёмки из EXIF (`мм / f/ / выдержка / ISO`) и датой. Переключатель расположения: **Поверх низа фото** или **Выносная рамка под фото** (Xiaomi 14 Ultra-стиль с зеркально размытым продолжением кадра).
  2. **`Manual (Aero + Текст)`** — та же адаптивная Aero-полоса с пользовательской подписью.
  3. **`Custom PNG`** — наложение пользовательского прозрачного `.png` автографа из `/sdcard/LMC8.8/WATERMARK/` в угол **Слева / По центру / Справа снизу** с заданной прозрачностью `0–100%` и перекодировкой через TurboJPEG с сохранением EXIF, ориентации и ICC-профиля.

### 3. Экспериментальный профиль `5.1 Exp`, жёсткая синхронизация шторки HDR и универсальное разрешение Camera2
- **Профиль `5.1 Exp` с сохранённым Sabre (`0n`):** новый пункт тональной кривой (`mode = 8`) в HUD объединяет контраст `GCam 5.1` (`_ContrastBlack = 1.18`, `_Dehaze = 1.50`), согласованную 33-точечную гамма-кривую `0xDBC318`, деликатную резкость (`OFF_SABRE_DETAIL`) без ореолов, защиту светов `-0.33 EV` и **полностью рабочий Sabre**. Прежний `AI Dynamic v92` не затронут.
- **Жёсткая синхронизация шторки HDR сверху слева (`0v`):** выбор **HDR Off / HDR+ / HDR++** жёстко синхронизирует `pref_hdrnet_key`, `pref_camera_hdrplus_option_available_key` и статус `HdrStatus`, устраняя конфликт флагов профиля с выбранным режимом съёмки.
- **Универсальное определение камер, `108 Мп` Samsung HMX (`BinningSwitcher`), HUD и архитектура (`0k`, `0m`, `0q`, `0s`, `0u`, `0w`):**
  - Исправлен неперекрывающийся отступ нижних кнопок `EV / AF / CA / Bin / f/Auto` над панелью зума (`xiaomi_controls_layout` поднят до `72dp`, `ev_dial_view` до `110dp` в `options_menu_container.xml`).
  - Детектор `isUltraHighResSensor` расширен под сенсоры **108 Мп Samsung HMX** (`apollo` / Mi 10 / Redmi Note 10 Pro, биннинговый массив ~27 Мп `6016×4512`), а `BinningSwitcher` и `ChromaticSwitcher` перенесены в XML-разметку, привязаны к активному ID камеры и обновлены (`9→1 (JPEG)` и 3-состояния Vibrance `+V1 / +V2`, префикс `Профиль:`).
  - Автокалибратор `DeviceSetup` (`0u` / `0k`): перебор логических и физических ID Camera2 (стандартная + `getHighResolutionOutputSizes` + `MAXIMUM_RESOLUTION` карты), автоисправление битых размеров из чужих XML, отсев RAW на Limited/Legacy HAL (`whyred` / `Redmi 13C`), отвязка AUX Exynos `_4/_5` и автолестница карантина OpMode.
  - Единый лимит серии и `ImageReader` (`0s`), атомарный откат GPU→CPU без двойной обработки тайлов в `makcam_turbojpeg.c`, надёжный переход в системную галерею (`dvr.smali` + Android 11 `<queries>`), 16 КБ ELF `PT_LOAD` выравнивание собственной библиотеки `libmakcam_turbojpeg.so`.

---

## Сборка и пакеты (7 OEM Package IDs)

Все 7 обфусцированных пакетов подписаны единым сертификатом (`SHA-256: 1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`), выровнены под 16 КБ страницы (`zipalign -c -P 16 4`) и проверены (`versionCode: 66263641`):

| Файл APK | Package ID | Назначение | SHA-256 |
| :--- | :--- | :--- | :--- |
| `VMC8.8_v99_vmcamera_obf.apk` | `com.google.android.vmcamera` | Основной пакет (обновление с прошлых версий VMC) | `0FE955A2D75F3CA54985142393A393C41CD9147999A5BD6159D28347348EC209` |
| `VMC8.8_v99_snapcam_obf.apk` | `org.codeaurora.snapcam` | Xiaomi, POCO, Redmi, ASUS, Motorola | `FE0632F02C019A2574C1DABC56866C7572E3B6A3189FABF79119D2DA6CB3AC12` |
| `VMC8.8_v99_aweme_obf.apk` | `com.ss.android.ugc.aweme` | Realme, OPPO, OnePlus (ColorOS / RealmeUI AUX) | `3317CF8D0EEE65E3984D175DC05063D39EB963E66743C578855697E26FDDFE5D` |
| `VMC8.8_v99_qcamera3_obf.apk` | `org.codeaurora.qcamera3` | Snapdragon-устройства с белым списком `qcamera3` | `F579399A249544AA44958B2AF037B712316AF9206827573FFD1BEDF383197C97` |
| `VMC8.8_v99_ruler_obf.apk` | `com.samsung.android.ruler` | Samsung Galaxy (OneUI AUX) | `91D3B01000C9AE41DC692F732C9D4FD434114FEFC8051E0C32A7D8AED9A6C009` |
| `VMC8.8_v99_scan3d_obf.apk` | `com.samsung.android.scan3d` | Samsung Galaxy (альтернативный AUX ID) | `B5270A8BAFA339ECA0E9068FD5C6BD8E807CF82C06308EC33FCA8F893DF97AAB` |
| `VMC8.8_v99_glens_obf.apk` | `com.google.android.GoogleCameraEng` | Google Pixel и чистый AOSP | `D2A839707154C7F7BD3D0F1CD9450D9F3393EEC470F06DED3D4433AB6B5E1270` |
