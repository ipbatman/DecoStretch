# DecoStretch 2.1.0 — comparative validation

## English

The comparison covers the 23 profiles shared by DecoStretch, ImageJ DStretch and PyDecorrelation Stretch. ASTER is excluded because it is an additional DecoStretch mode.

### Run the supplied example

1. Open **Analysis → Scientific validation → Compare with ImageJ / PyDecorrelation…** in DecoStretch.
2. Select `docs/external-comparison/manifest.json` in the installed application or source directory.
3. Save the report as JSON, CSV or HTML in a writable directory.

The manifest contains 46 cases: 23 for each reference engine. The supplied synthetic 128 × 96 RGB image and 23 PNG references were processed using the actual PyDecorrelation Stretch API from Git revision `8d30b47330b2205076ce25e99b84191a85eb943b`. The recorded reference environment uses OpenCV 4.12.0, NumPy 2.2.6 and Numba 0.68.1. ImageJ cases are skipped because external ImageJ results have not been supplied.

### Compare your own photograph

1. Choose **Create comparison manifest…**, select the original photograph and save the JSON manifest in a writable directory. The source's decoded RGB pixel SHA-256 is recorded.
2. Generate reference images using the external implementation, with geometric alignment and the same source. Use lossless PNG. Copy them into the paths specified in the manifest (by default `references/imagej/PROFILE.png` and `references/pydecorrelation/PROFILE.png`).
3. Enter the exact external version or commit and provenance in `engines`. For each case, document the reference scale, all corrections and any other settings in `reference_parameters`. Match the DecoStretch settings, record the rationale in `mapping_note`, then set `mapping_confirmed` to `true`. If you have a verified reference pixel hash, record it as `reference_pixel_sha256`.
4. Run **Compare with ImageJ / PyDecorrelation…**. The report records measured, skipped and error cases, profile coverage, input and output hashes, parameters, execution backend, timing and pixel-level comparison metrics. A missing reference or unconfirmed parameter mapping is skipped. Incorrect dimensions, a mismatching reference hash or invalid settings are errors. A mismatching source hash aborts the run.

The default template uses external scale 15, full strength, covariance, no ROI or corrections, and the minimum configurable DecoStretch eigenvalue regularization. The nominal comparison maps PyDecorrelation scale to a working-space target deviation of 45 for RGB and Y profiles, 22.5 for LAB and most L profiles, 11.25 for LRE, and a fixed-matrix scale of 15 for CRGB/RGB0/LABI. Verify the mapping for ImageJ and any other external versions independently. Numerical differences may arise from regularization, color conversion, numeric precision, clipping, integer rounding or algorithm differences. Do not infer algorithm equivalence from one scene or a single SSIM number.

### Command line

From the DecoStretch source directory:

```powershell
python validation.py --external-template photo.png --output comparison.json
python validation.py --external-comparison comparison.json --output comparison-report.html
```

For an installed Windows copy, use its runtime and launcher (adjust the install path if needed):

```powershell
& "$env:ProgramFiles\DecoStretch\runtime\python.exe" -I "$env:ProgramFiles\DecoStretch\launcher.pyw" --validation --external-comparison comparison.json --output comparison-report.html
```

Optional reference generation uses the separately installed external project's Python environment. The included script calls its genuine API and records the nominal scale mapping and output hashes. It does not include or install the external package:

```powershell
python path/to/generate-pydecorrelation-references.py comparison.json --revision EXACT_VERSION_OR_COMMIT
```

Use a lossless RGB PNG source for the generator (it verifies decoded pixel identity). The generator refuses to overwrite reference files unless explicitly invoked with `--replace`. For ImageJ, produce the references using the original plugin and fill in the manifest manually.

### Measured results

- [Comparative report (HTML)](validation-results/DecoStretch-2.1.0-external.html), [JSON](validation-results/DecoStretch-2.1.0-external.json), [CSV](validation-results/DecoStretch-2.1.0-external.csv).
- [Internal software checks (HTML)](validation-results/DecoStretch-2.1.0-suite.html).
- PyDecorrelation Stretch: 23/23 profiles measured, median local RGB SSIM 0.999212, median mean CIEDE2000 0.407178. RGB, ten Y profiles and two fixed RGB matrices showed a maximum channel difference of one level on the supplied scene. LAB-family and LABI differences were larger (minimum SSIM 0.988309).
- ImageJ: 0/23 measured. Independent archaeological validation and Windows/CUDA verification are pending.
- Internal Linux software checks: 231/231 passed; CUDA skipped because CuPy was unavailable. The new workflow test uses deliberately self-generated fixtures solely to verify the reporting and error handling.

The synthetic example is a reproducible technical comparison, not an archaeological field study, proof of exact replication, or a substitute for independent expert review.

## Русский

В версии 2.1.0 реализовано сравнение 23 общих режимов DecoStretch, ImageJ DStretch и PyDecorrelation Stretch. ASTER не входит в перечень общих режимов.

### Проверка готового примера

1. В разделе «Анализ» нажмите «Сравнение с ImageJ / PyDecorrelation…».
2. Откройте `docs/external-comparison/manifest.json` из каталога установки или исходников.
3. Укажите место сохранения отчёта в HTML, CSV или JSON.

Манифест содержит 46 проверок: по 23 на каждую внешнюю реализацию. В комплект входят синтетический исходный кадр 128 × 96 и 23 эталона, реально полученные через API PyDecorrelation Stretch (коммит `8d30b47330b2205076ce25e99b84191a85eb943b`). Проверки ImageJ пропускаются до предоставления изображений, полученных из оригинального плагина.

### Собственные изображения и внешние эталоны

1. Нажмите «Создать манифест сравнения…», выберите исходное изображение и сохраните JSON в доступной для записи папке. Манифест фиксирует SHA-256 декодированных RGB-пикселей.
2. Получите PNG-эталоны в ImageJ DStretch и/или PyDecorrelation Stretch. Размеры, ориентация и расположение пикселей должны совпадать. Разместите изображения по путям из JSON (по умолчанию `references/imagej/ИМЯ_РЕЖИМА.png` и `references/pydecorrelation/ИМЯ_РЕЖИМА.png`).
3. Запишите точную версию/коммит и происхождение эталонов в `engines`, параметры внешней обработки в `reference_parameters`, соответствующие параметры DecoStretch в `settings` и обоснование сопоставления в `mapping_note`. После проверки установите `mapping_confirmed: true`. Если известна контрольная сумма пикселей эталона, укажите `reference_pixel_sha256`.
4. Запустите сравнение. Отчёт содержит статусы, метрики по каждому режиму, суммарное покрытие, параметры, контрольные суммы, фактическое устройство и время обработки.

Шаблон использует внешний scale 15, интенсивность 100%, ковариацию и минимальную настройку ограничения усиления шума, без коррекции и ROI. Для PyDecorrelation сопоставление проверено по коэффициентам исходного кода: RGB/Y — отклонение 45, LAB и большинство L — 22,5, LRE — 11,25, фиксированные матрицы — 15. Для ImageJ и других версий это сопоставление требует подтверждения.

Генератор `generate-pydecorrelation-references.py` выполняется в отдельном окружении установленного PyDecorrelation Stretch. Примеры команд приведены в английской части. Пакет PyDecorrelation Stretch не входит в установщик DecoStretch.

### Результаты

- [Отчёт сравнительной валидации](validation-results/DecoStretch-2.1.0-external.html).
- PyDecorrelation Stretch: измерены 23/23 режима, медиана локального SSIM — 0,999212, медиана среднего ΔE00 — 0,407178. Для RGB, десяти Y-профилей и двух фиксированных RGB-матриц максимальная разница канала составила один уровень. В LAB-профилях и LABI различия больше (минимальный SSIM 0,988309).
- ImageJ: 0/23 измерений. Необходимы эталоны из оригинального плагина.
- Внутренние испытания: 231/231 проверок пройдены в Linux. CUDA пропущена из-за отсутствия CuPy.

Эти результаты характеризуют техническое сравнение на одной синтетической сцене. Независимая экспертиза на реальных фотографиях, окончательная проверка соответствия ImageJ и измерения на Windows/CUDA ещё предстоят.
