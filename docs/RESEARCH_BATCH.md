# DecoStretch 2.1.1 — исследовательская пакетная обработка / Research batch

## Русский

1. Откройте «Вычисления → Исследовательская пакетная обработка…».
2. Выберите исходные фотографии (можно сразу несколько) и существующую папку для результатов.
3. Проверьте соответствие идентификаторов DS001, DS002 и т. д. исходным файлам в списке. В интерфейсе файлы упорядочиваются по полному пути.
4. При наличии независимо подготовленных масок выберите папку масок. Этот шаг можно пропустить.
5. Нажмите «Начать обработку». После завершения нажмите «Открыть научный отчёт».

Каждая фотография обрабатывается во всех 24 режимах. Для восьми фотографий планируется 192 результата. Программа сохраняет PNG в полном разрешении, интенсивность 100%, стандартное целевое отклонение каждого режима, подавление шума −4 (отношение минимального собственного значения 10⁻⁴), без ROI и дополнительных коррекций. Для ASTER включается нормализация каналов. Программа использует текущий выбор CPU/CUDA и записывает фактический вычислительный режим. Расчёт метрик выполняется на CPU.

В выбранной папке создаётся отдельная папка `DecoStretch-study-...` с уникальным именем:

```text
DecoStretch-study-.../
  images/
    DS001/
      LAB.png
      RGB.png
      ...
    DS002/
      ...
  report.html
  report.csv
  report.json
```

JSON содержит полные настройки, контрольные суммы исходных и обработанных RGB-пикселей, сведения о среде, фактическом устройстве, времени, результатах и ошибках. CSV содержит по одной строке на запланированный режим каждой фотографии, HTML содержит сравнительную таблицу со ссылками на PNG. JSON обновляется после каждого результата. При отмене текущий режим завершается, остальные отмечаются как пропущенные, затем сохраняются все три формата отчёта. Ошибка отдельного режима или исходника не останавливает остальные вычисления. Исходники и предыдущие запуски сохраняются.

### Маски и интерпретация

Для CNR и SNR подготовьте две PNG-маски на фотографию в том же размере и ориентации, что и декодированный исходник. Имена для DS001: `DS001_foreground.png` (предполагаемый пигмент) и `DS001_background.png` (порода). Белые пиксели >127 включают область, чёрные исключают; области не должны пересекаться, в каждой должно быть минимум два пикселя. Используйте одинаковые маски для всех 24 режимов. Если масок нет, рассчитываются остальные метрики. Неполная или некорректная пара отмечается в отчёте, обработка продолжается без масок.

SSIM, MSE, MAE, PSNR и ΔE00 характеризуют изменение оригинала. Энтропия, Colorfulness и Clipping описывают статистические характеристики изображения. CNR, SNR и CNR Lab характеризуют контраст выбранных областей. Высокие значения метрик сами по себе не подтверждают наличие пигмента или эффективность археологической интерпретации.

### Командная строка

```powershell
python validation.py --research-batch DS001.png DS002.png --output results
python validation.py --research-batch DS001.png DS002.png --output results --masks-dir masks --use-cuda
```

Папка `results` должна существовать. В CLI идентификаторы соответствуют порядку переданных файлов. Без `--use-cuda` обработка выполняется на CPU. В установленной программе можно использовать собственный Python и `launcher.pyw --validation`.

## English

Open **Computing → Research batch processing…**, select multiple originals and an existing output directory, check the DS001, DS002, etc. identifiers and optionally select a mask directory. Start processing and open the research report when finished.

The application processes each original in all 24 profiles at full resolution (192 results for eight originals). It uses 100% strength, each profile's default target deviation, noise control −4, no ROI or corrections, with channel normalization enabled for ASTER. The current CPU/CUDA selection is retained and the actual backend is recorded. Metrics are evaluated on CPU.

Each run creates a unique folder with one PNG per profile, grouped by source ID, and a linked HTML overview, a row-per-profile CSV and a complete JSON protocol with settings, decoded pixel hashes, environment and execution information. JSON is checkpointed after each result. Cancellation completes the current profile and records subsequent profiles as skipped. Errors are recorded per original or profile, and previous runs and originals are preserved.

Optional PNG masks are named `DS001_foreground.png` and `DS001_background.png` (and similarly for each source ID). Masks must match the decoded image dimensions and alignment, contain at least two white pixels each and have no overlap. CNR/SNR and Lab CNR use the same masks across all profiles. Missing or invalid masks leave mask-specific metrics unavailable; other metrics and processing continue. SSIM, ΔE00 and related measurements compare the enhanced image with the original. They do not establish archaeological accuracy.

The CLI accepts `python validation.py --research-batch IMAGE1 IMAGE2 --output EXISTING_DIRECTORY [--masks-dir DIRECTORY] [--use-cuda]`. Source IDs follow CLI argument order (the GUI sorts paths). The installed launcher also accepts `--validation` followed by these arguments.
