# VMC 8.8 v99fix2 — Release Notes (RU)

🌐 **[English](RELEASE_NOTES_v99fix2_EN.md)** | **Русский**

**Версия:** `VMC 8.8 v99fix2` (`versionCode: 66263643`)  
**Дата:** 1 декабря 2026

---

## Что нового в v99fix2

### 1. Исправление имён файлов фото, полная диагностика Camera2 HAL и возврат LUT / Водяного знака в UI
- **Исправлен тройной суффикс в именах снимков (`v92_v99_v92` → `v99_v92`):** доработаны `DeviceSetup.initialize()`, `photoSuffix()` и `formatPhotoFilename()` — теперь сборки `v99fix*` корректно подставляют `v99` в режиме `Auto` и не дублируют версию конфига (`Dynamic v99_v92`, `Auto v99_v92`, `ClassicStyle Dynamic v99_v92`, `GCam5.1 FilmStyle v99_v92`).
- **Появились кнопки `LUT` и `Водяной знак` в интерфейсе (`classes4.dex` + левая шторка HUD):** исправлена ошибка упаковщика `package_v31.py`, пропускавшего `classes4.dex`, благодаря чему кнопки `LUT` и `WM` наконец упакованы в правое выдвижное меню `OpenButtonListRight` (вместе с `EVSwitcher.applyOffset`), а также продублированы компактными кнопками быстрого доступа прямо в левой шторке HUD VMC.
- **Полный дамп таблиц Camera2 HAL в `setup.json`:** `DeviceSetup.describe()` теперь записывает `hardwareLevel`, `pixelArraySize`, `rawSizes`, `jpegSizes` (включая `highResolution`), `maxResolutionRawSizes`, `maxResolutionJpegSizes` (API 31+) и `supportsIszKey` по каждой камере — одного файла `/sdcard/LMC8.8/CurrentSetup/setup.json` от пользователя достаточно для полной проверки 108/200 Мп HAL без ПК и ADB.

### 2. Фикс вылета и чёрного экрана Samsung Galaxy A56 (`a56x`) и защиты для Vivo (`PD2464`)
- **Устранено падение `NullPointerException` в `kpo.<init>` на Samsung A56 (`SM-A566E`, Exynos `s5e8855`, Android 17):** добавлены безопасные обходы в `cgv.smali`, `kpo.smali` и `gls.smali` при `GetC2api() == 0` / нон-RAW режиме, когда карта потоков не содержит `Lgml.c` (`RAW_WIDE`) — конвейер больше не сбрасывает карту потоков в пустую `Lmyz.a` и запускает `SurfaceView + YUV`.
- **Защиты для Vivo V2464A (`PD2464`):** добавлен `DeviceSetup.safeGetCharacteristics()` в `th.smali` (откат на кешированные характеристики при временном `CAMERA_DISCONNECTED (2)`) и безопасная проверка отсутствующих view (`CutoutBar`, `FrontLensIndicatorOverlay`, `social_*_stub`) в `gwr.smali` + `jew.smali`.

### 3. Поправка EV, ручной денойз без автокалибратора, отступ панели и 27 Мп HMX
- **Точное ограничение `EV` и рабочий ручной денойз:** `Shamim.GetAeCompension()` зажимается через `HdrStatus.clampAeOffset()` в реальный `CONTROL_AE_COMPENSATION_RANGE` сенсора; `DeviceSetup.useBundledNativePatches()` уступает место внешней библиотеке только если пользователь реально выбрал сторонний `.so` (`pref_libs* != 0`), позволяя использовать ручной денойз и тонмапы (`5.1`, `Cupertino`, `exp51`) на комплектной `libgcastartup.so` даже при выключенном `AutoProfile`.
- **Автоматический отступ нижней панели и доработки интерфейса:** нижняя панель `EV / AF Auto / CA` и шкала `ev_dial_view` динамически повторяют отступ кнопок цифрового зума от нижнего края видоискателя (`Badge.placeXiaomiControls`), пункты `Natural / Rich` визуально тускнеют при выключенном `Chroma Vibrance`, обновлена справка `ChromaticSwitcher` и универсальные подписи сенсора (вместо привязки к `IMX686`, `287` строк перевода), а диалог `BinningSwitcher` адаптирован под 27 Мп бинненый поток 108 Мп Samsung HMX (`~27→6.8/3 Мп`).

### 4. Подключённые нативные библиотеки и ISZ + зелёная рамка кнопок `1.2×` / `1.5×`
- **Задействованы встроенные библиотеки:** восстановлена неразрушающая фоновая телеметрия `HtpPhotoAnalyzer` (`libonnxruntime*.so` + `libQnn*.so` раз в сессию с записью в `setup.json`), инициализация `TfLiteBridge` + `libQnnGpu.so` в профиле оборудования, обёртка `NativeYuvDecoder` (`GPUImageNativeLibrary` → `libyuv-decoder.so`) и JNI-класс `org.brotli.wrapper.dec.DecoderJNI` для `libbrotli.so`.
- **Рабочий ISZ и зелёная окантовка кнопок `1.2×` и `1.5×`:** настройка `EnableInsensorZoom` переведена из отладочного флага в штатный путь сессии/запросов `HdrStatus`, а в `LensControl` добавлена зелёная окантовка кнопок `1.2×` и `1.5×`, которая загорается строго при реальном подтверждении `EnableInsensorZoom == 1` в `TotalCaptureResult` HAL.

---

## Сборка и пакеты (7 OEM Package IDs)

Все 7 обфусцированных APK подписаны единым сертификатом (`SHA-256: 1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`), выровнены под 16 КБ страницы (`zipalign -c -P 16 4`) и проверены (`versionCode: 66263643`):

| Файл APK | Package ID | Назначение | SHA-256 |
| :--- | :--- | :--- | :--- |
| `VMC8.8_v99fix2_obf.apk` | `com.google.android.vmcamera` | Основной пакет (обновление прошлых сборок VMC) | `67ABA23F4B11F4AE01F59A673BBCE4504BB5D04E0CA3169243C6055A8A5046C8` |
| `VMC8.8_v99fix2_snapcam_obf.apk` | `org.codeaurora.snapcam` | Xiaomi, POCO, Redmi, ASUS, Motorola | `BA08F806D8F1454751DCDE1D004FA9A21C2433766227CDE61D73C5B425841B10` |
| `VMC8.8_v99fix2_aweme_obf.apk` | `com.ss.android.ugc.aweme` | Realme, OPPO, OnePlus (ColorOS / RealmeUI AUX) | `A228CC1A50C3AA6E0560AF658E87C2C2809535CF6637A9EAB90BF9BF8807EA90` |
| `VMC8.8_v99fix2_qcamera3_obf.apk` | `org.codeaurora.qcamera3` | Snapdragon-устройства с белым списком `qcamera3` | `60038394B4DB4EADE063B9B07F72CE2FF3EB61A2CA15C70B90C04FDAD2510554` |
| `VMC8.8_v99fix2_ruler_obf.apk` | `com.samsung.android.ruler` | Samsung Galaxy (OneUI AUX) | `4EC5DE28C79D39F86C4DADA2CC3ABBE76636F962DC0D1C8EB0A484B24BFF6923` |
| `VMC8.8_v99fix2_scan3d_obf.apk` | `com.samsung.android.scan3d` | Samsung Galaxy (альтернативный AUX ID) | `AE5CA288EBA3B2ACB01705C2AC8CA0A18EA51E8F8C80A03185FE7A54A7DF385D` |
| `VMC8.8_v99fix2_glens_obf.apk` | `com.google.android.GoogleCameraEng` | Google Pixel и чистый AOSP | `6F13D4DD71549B085E85A73C33D078C5A2C928DA0E70EAB065949533B7622EB3` |
