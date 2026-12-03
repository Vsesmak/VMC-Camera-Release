# VMC 8.8 v100 — Release Notes (RU)

🌐 **[English](RELEASE_NOTES_v100_EN.md)** | **Русский**

**Версия:** `VMC 8.8 v100` (`versionCode: 66263644`)  
**Дата:** 4 декабря 2026

---

## Что нового в v100

### 1. Универсальная база детализации и шумоподавления (`S21 FE` и новые устройства)
- **Убран глобальный замыл деталей в `AutoHighlightPatch.java`:** отменены занижения резкости (`_SharpBig = 0.50`, `_SharpA = 0.875`) и размытие Sabre (`_SabreDetail = 1.5`), в режиме `Auto` выключено принудительное временное/пространственное замыливание (`Wiener = -1.0`), а `ChromaSmoothing` возвращён с `2.00` к стоковому `1.00`. Кэш патченой библиотеки переведён на `makcam-v100-*`.
- **Санитайзер шумомоделей в `ModelDatabase.java`:** автоматическая коррекция отрицательных коэффициентов `B/D` и одноканальных выбросов во всех `429` моделях каталога `noise_models.json.gz`, а также мягкий ограничитель завышенного HAL `SENSOR_NOISE_PROFILE` (`buildPairsFromHardwareSample`) и приоритетный отбор чистых моделей без провалов в тенях.
- **Поддержка Samsung S21 FE (`SM-G990*` / `r9q`) и исправление `isExynos()`:** добавлен подбор шумомоделей для `IMX555` (`#450/451`), `HI847` (`#448`), `IMX258` (`#207`) и `IMX616` (`#452/453`); удалена ошибочная эвристика `sm-s9*` из `isExynos()`, ложно определявшая Snapdragon S22/S23/S24 как Exynos.
- **Sabre для 8 Мп телеобъективов (`7.5+ Мп`) и изоляция `ai.xml`:** порог `sabreSafe` снижен с `8.0f` до `7.5f` Мп (включает Sabre на модулях `3264×2448 = 7.99 Мп`); K30-специфичные `lib_sharp_*`, `lib_sabre_detail_*`, `pref_noise_modeler_manual_*`, `pref_awb_*` и `pref_operation_mode_normal_key*` больше не проливаются на чужие устройства при применении профиля.

### 2. Честный режим `Автокалибровщик: ВЫКЛ` и калибровка Redmi K30 Pro Zoom (`lmipro`)
- **Перекрыты обходы при `Автокалибровщик: ВЫКЛ`:** `DeviceSetup.enhanceSystemColorMatrix()`, `AutoHighlightPatch.load()` и `HdrStatus.useWideMergeFallback()` теперь строго учитывают состояние глобального переключателя `autoCalibratorEnabled()` и не вмешиваются в ручной XML-режим.
- **Полная калибровка `lmipro` (`Dynamic v92` и `Auto`):**
  - Исправлена модель `LMIPRO IMX686` (`#204`, убраны отрицательные смещения `B`); для телеобъектива `3×` (`S5K3M5`) и ширика `0.6×` (`OV13B10`) выбраны чистые модели без отрицательных смещений и перекоса синего (`#329 OnePlus8Pro S5K3M5 3` и `#399 RedmiNote10S OV13B10 1`, фронтальная — `#276 GC02M1`) во всех XML-профилях (`ai.xml`, `classic.xml`, `film.xml`, `ai_gc51.xml`) и `Auto`.
  - Для ширика `lmipro` (`ID 3`) снят принудительный сброс `merge=0, Sabre=false` в `useWideMergeFallback()`, основной `AWB` переведён на `19` (`Sony IMX686`), смягчена нижняя часть `lib_user_curve_key_*` для сохранности теней без потери контраста.

### 3. Универсальная смена диафрагмы по тапу (`ApertureSwitcher`)
- **Динамические ступени под любой поддерживаемый сенсор:** `DeviceSetup.getAvailableApertures()` читает `LENS_INFO_AVAILABLE_APERTURES` (с 9-ступенчатым фолбэком `{1.63..4.0}` для `aurora`).
- **Цикл по тапу:** `Авто (f/Auto)` → `По умолчанию (f/Def)` → самая открытая → промежуточная 1 → промежуточная 2 → самая закрытая → снова `f/Auto`.
- По долгому тапу открывается ползунок по всем доступным значениям конкретной камеры; в `HdrStatus.applyDistortion()` снято ограничение только `ID 0`. Примечание по Xiaomi 14 Ultra (`aurora`): доработка физического срабатывания лепестков через режим Pro-сессии перенесена на **`v101`**.

### 4. Графика, тонмапы ACES / AgX, один проход JPEG и UI/совместимость `v100`
- **Однопроходный конвейер TurboJPEG + ACES/AgX:** прямое кодирование из RAW RGB/YUV в один JPEG без промежуточного пересжатия (`Q=97` по умолчанию), ускоренное NEON (вариант 3) и Rec.709, плюс кинематографические кривые **`ACES`** (AMPAS / Krzysztof Narkowicz, Apache-2.0) и **`AgX`** (Troy Sobotka, MIT) через GLES 3.0 и NEON; вынесена история многокадровых серий в `shots_history.json` + короткая сводка `last_shot.txt`.
- **Защита `LibPatcher` от десятичных float-строк (фикс «чёрного квадрата»):** добавлена проверка `DeviceSetup.isValidHexPatch()` в `LibPatcher.setValueHex` / `setValueHexToo` и очистка устаревшего кэша `libpatched_jni*.so` при обновлении `versionCode` (`clearStalePatchedLibsOnUpdate`), предотвращающая повреждение ARM64-инструкций `FMOV` при XML-ключах вида `0.28`/`1.08` (подтверждено на `MakCam_X14Ultra_Dynamic_v1.xml`).
- **`EV 0.0`, переключатели и цвета `9.x`:** базовая поправка `0.0 EV` (`0z`), исправление синхронизации `HDRNet`, изоляция `LibPatcher` (`libpatched_jni_<camId>.so`), работа пресетов тонмапа `GCam 9.x` с синхронизацией гаммы `P3/sRGB`.
- **HUD, вырез дисплея, галерея и стабильность:** независимый от системного автоповорота разворот HUD по датчику с гистерезисом ±30°, настраиваемый вертикальный сдвиг видоискателя `Cut Display` (`0 / 56 / 76 / 96 dp`), точный отступ нижней левой панели (`MarginStart` + `OnLayoutChangeListener` на `viewfinder_frame` без наезда на боковую шторку) и её позиционирование над зумом, 1-тап открытие галереи (`FileProvider`, префикс `IMG_`), `camera.gpu_sampled_image = false` по умолчанию, исправления Android 10 (SDK 29) и совместимости Vivo/Galaxy A56.

---

## Сборка и пакеты (7 OEM Package IDs)

Все 7 обфусцированных APK подписаны единым сертификатом (`SHA-256: 1e08a903aef9c3a721510b64ec764d01d3d094eb954161b62544ea8f187b5953`), выровнены под 16 КБ страницы (`zipalign -c -P 16 4`), размер каждого — `339 000 328` байт (`versionCode: 66263644`):

| Файл APK | Package ID | Назначение | SHA-256 |
| :--- | :--- | :--- | :--- |
| `VMC8.8_v100_obf.apk` | `com.google.android.vmcamera` | Основной пакет (обновление прошлых сборок VMC) | `F61B0909C09934D6510BA92866580EB0E286AA7CBF1744EC922AA426D39642BD` |
| `VMC8.8_v100_snapcam_obf.apk` | `org.codeaurora.snapcam` | Xiaomi, POCO, Redmi, ASUS, Motorola | `E5E7335A0AFC870D3CF49CEF96F8DA1CFED89FCB89A4D854DA18D47B7BE330D5` |
| `VMC8.8_v100_aweme_obf.apk` | `com.ss.android.ugc.aweme` | Realme, OPPO, OnePlus (ColorOS / RealmeUI AUX) | `D3042598E73FEE669AB8ECDE70427EA88558F02542BB58A8DE11E6D96EDD141E` |
| `VMC8.8_v100_qcamera3_obf.apk` | `org.codeaurora.qcamera3` | Snapdragon-устройства с белым списком `qcamera3` | `45073CFD6BFD581E439F2E76198140F703F9F84D66E66691BBACF6AA73E56969` |
| `VMC8.8_v100_ruler_obf.apk` | `com.samsung.android.ruler` | Samsung Galaxy (OneUI AUX) | `936C0C310F2F755995DF006E87EFCE23F84C49C355E20E0A77A9FC10C8F5375A` |
| `VMC8.8_v100_scan3d_obf.apk` | `com.samsung.android.scan3d` | Samsung Galaxy (альтернативный AUX ID) | `63C0E31AF118538E82655785A2E7E35977B5B628582B8CCECCC96BE4F1446E46` |
| `VMC8.8_v100_glens_obf.apk` | `com.google.android.GoogleCameraEng` | Google Pixel и чистый AOSP | `3E2AF953F3BAA306A2F57005E12359A069A0C4DCB1210B3BA0FBA995B1BC8AD4` |
