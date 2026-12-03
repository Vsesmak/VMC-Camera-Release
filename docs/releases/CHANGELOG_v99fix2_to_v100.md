# Changelog: VMC 8.8 v99fix2 → v100 (RU)

- **Версия:** `66263643` (`v99fix2`) → `66263644` (`v100`)
- **Автокалибровщик и детализация (`ModelDatabase`, `AutoHighlightPatch`, `DeviceSetup`):**
  - Санитайзер `429` шумомоделей в `ModelDatabase.sanitizeNoiseVector()` (исправление отрицательных `B/D` и выбросов >3× по каналам) + ограничение завышенных HAL offsets в `buildPairsFromHardwareSample()`.
  - Удалено принудительное снижение резкости (`_SharpBig 0.50`, `_SharpA 0.875`, `_SabreDetail 1.5`) и `Wiener = 0.50` / `ChromaSmoothing = 2.0` в режиме `Auto` (`AutoHighlightPatch.java`).
  - Изоляция K30-Pro (`ai.xml`) hex-ключей LibPatcher на `!isLmipro()`, снижение порога `sabreSafe` до `7.5 Мп`, исправление `isExynos()` для Snapdragon `SM-S9*`.
  - Поддержка Samsung S21 FE (`r9q` / `SM-G990*`): `IMX555`, `HI847`, `IMX258`, `IMX616`.
- **Redmi K30 Pro Zoom (`lmipro`) и честный переключатель `Автокалибровщик: ВЫКЛ`:**
  - Перекрыты утечки в `enhanceSystemColorMatrix()`, `AutoHighlightPatch.load()` и `HdrStatus.useWideMergeFallback()` при выключенном автокалибраторе.
  - Восстановлены модели шума (`#204 IMX686`, `#329 S5K3M5`, `#399 OV13B10`, `#276 GC02M1`), `AWB = 19`, `Sabre Wide = 1`, возвращена резкость в XML-профилях (`ai.xml`, `classic.xml`, `film.xml`, `ai_gc51.xml`).
- **Диафрагма по тапу (`ApertureSwitcher` + `DeviceSetup` + `HdrStatus`):**
  - Динамический опрос `LENS_INFO_AVAILABLE_APERTURES` (с фолбэком 9 ступеней на `aurora`), тап-цикл `f/Auto → f/Def → f_min → 2 промежуточных → f_max → f/Auto`, слайдер на удержание и работа с любым ID с переменной диафрагмой (физическое переключение `aurora` через Pro-сессию запланировано в `v101`).
- **Пайплайн JPEG / ACES / AgX / HUD / UI / Android 10:**
  - Однопроходное кодирование TurboJPEG (`Q=97`), NEON Rec.709, шейдеры `ACES` и `AgX`, вынос истории в `shots_history.json` и `last_shot.txt`.
  - Валидатор `DeviceSetup.isValidHexPatch()` + `clearStalePatchedLibsOnUpdate()` в `LibPatcher` (устраняет чёрные снимки при десятичных float-ключах вроде `0.28`/`1.08`).
  - Поворот HUD по датчику с гистерезисом ±30°, настройка вертикального сдвига `Cut Display` (`0 / 56 / 76 / 96 dp`), отступ нижней левой панели по `MarginStart` + `viewfinder_frame` без захода на боковую полосу и над зумом, `EV 0.0`, 1-тап галерея `FileProvider`, `camera.gpu_sampled_image = false`, префикс `IMG_`, фиксы SDK 29 / `a56x` / `PD2464`.
