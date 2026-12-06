# DecoStretch 2.3.5 — сравнительный просмотр / Comparative view

## Порядок работы

1. Откройте снимок, при необходимости выделите ROI и запустите «Исследования → Автоподбор режима…». После ранжирования нажмите «Сравнительный просмотр…». Программа использует оригинал и уже рассчитанные результаты, без повторного запуска 24 режимов.
2. Сравнительный просмотр доступен только из окна автоподбора. При выбранном ROI сравниваются предпросмотры одного и того же фрагмента (до 1100 пикселей по длинной стороне без увеличения).
3. Выберите нужные изображения в списке (Ctrl/Shift для множественного выбора). Выберите 2, 4 или 6 панелей на странице; стрелки переключают страницы. Колесо мыши масштабирует, левая кнопка перемещает, правая вписывает изображение в панель. По умолчанию вид синхронный, флажок позволяет отключить синхронизацию.
4. «Контактный лист (PNG)» показывает лист из всех выделенных изображений, даже если они находятся на разных страницах. Просмотрите и сохраните лист. Каждый кадр имеет подпись; лист использует до четырёх столбцов. Подписи длинных имён сокращаются.
5. На вкладке «Карта различий» выберите A и B, метрику и нажмите «Рассчитать». Можно сохранить визуальную карту PNG с цветовой шкалой и идентификаторами изображений.

## Метрики

* **ΔE00** — CIEDE2000 для каждого пикселя после преобразования RGB в CIELAB D65. Фиксированная визуальная шкала 0–50; значения выше 50 показываются самым ярким цветом.
* **RGB** — среднее абсолютное изменение трёх цветовых каналов в единицах RGB8: (|ΔR|+|ΔG|+|ΔB|)/3. Шкала 0–255.
* Чёрный цвет означает нулевую разницу. Светлые цвета отмечают большую разницу. В интерфейсе указаны среднее, максимум и доля значений выше верхней границы шкалы.

Карты относятся к предпросмотру и показывают изменения цвета. Они не подтверждают существование пигмента, не выполняют автоматическое геометрическое совмещение и не заменяют экспертную оценку. Контактные листы и карты предназначены для сравнительной визуализации; для полноразмерных численных метрик используйте существующий инструмент научной валидации.

## English

After automatic ranking, open Comparative view to inspect the original and cached results. This feature is available exclusively in the automatic profile selection dialog. Up to 24 results and the original are available; the same ROI is cropped before generating previews (up to 1100 pixels on the longest edge). Select multiple images and view 2, 4 or 6 per page with optional synchronized zoom, pan and right-click fit. Preview and export a labelled PNG contact sheet for all selected images, including those on other pages.

The Difference map tab compares any pair using per-pixel CIEDE2000 (fixed display scale 0–50, values above 50 saturated) or mean absolute RGB8 channel difference (0–255). Inspect mean, maximum and percentage above the scale, and export a PNG with a labelled color scale. These maps visualize color differences on previews, require aligned images and do not establish pigment identity. Full-resolution numerical comparison remains available in scientific validation.
