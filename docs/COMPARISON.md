# DecoStretch 2.5.2 — сравнительный просмотр / Comparative view

## Порядок работы

1. Откройте снимок, при необходимости выделите ROI и запустите **«Исследования → Автоподбор режима…»**. После ранжирования нажмите **«Сравнительный просмотр…»**. Окно использует уже рассчитанные предпросмотры. Если задан ROI, они показывают один и тот же фрагмент.
2. Выберите раскладку на **2, 4 или 6 панелей** и отметьте нужные профили. Первая панель показывает оригинал или исходный фрагмент ROI. Размер окна можно менять, потянув за край или угол.
3. Колесо мыши и ползунок **«Масштаб»** синхронно меняют увеличение всех панелей. Перетаскивание левой кнопкой сдвигает кадры вместе. Правая кнопка мыши и **«Вписать»** сбрасывают масштаб и смещение.
4. Нажмите **«Контактный лист PNG…»**, чтобы сохранить оригинал и выбранные предпросмотры одним изображением.

## Метрики

В основном окне кнопки **RGB Δ** и **ΔE00** сравнивают оригинал с текущим результатом или выбранным предпросмотром автоподбора. Кнопка **«Результат обработки»** возвращает обычный вид результата.

- **ΔE00** — цветовое различие по CIEDE2000 для каждого пикселя. Верхняя граница цветовой шкалы — 50. Значения выше 50 отображаются тем же цветом, что и 50.
- **RGB Δ** — средняя абсолютная разница трёх каналов в каждом пикселе по шкале 0–255.
- Чёрный цвет соответствует нулевой разнице. Шкала идёт через красный и жёлтый к белому по мере роста разницы.

Для полноразмерных численных метрик используйте **«Исследования → Сравнение изображений…»** или подкоманду `compare` для двух готовых снимков. Перед сравнением двух файлов выровняйте изображения и проверьте, что их размеры совпадают. Карты показывают величину цветовых изменений. Для выводов о пигменте нужна независимая проверка.

## English

1. Open an image, select an ROI if needed, and choose **Research → Automatic profile selection…**. Once ranking finishes, click **Compare previews…**. The window uses the previews already calculated for the same region.
2. Choose a **2-, 4- or 6-panel** layout and select the profiles to compare. The first panel shows the original image or the source ROI. Drag an edge or corner to resize the window.
3. Use the mouse wheel or the **Zoom** slider to change magnification across all panels. Drag with the left mouse button to pan the panels together. Right-click or click **Fit** to reset zoom and pan.
4. Click **PNG contact sheet…** to save the original and the selected previews in one image.

### Difference maps

The **RGB Δ** and **ΔE00** buttons in the main window compare the original with the current result or the selected ranked preview. Click **Processed result** to return to the regular result view.

- **ΔE00** shows per-pixel CIEDE2000 colour difference. The colour scale ends at 50. Values above 50 use the same colour as 50.
- **RGB Δ** shows the mean absolute difference across the three RGB channels at each pixel on a 0–255 scale.
- Black represents zero difference. The scale progresses through red and yellow to white as differences increase.

For full-resolution numerical metrics, use the image comparison command in the **Research** menu or the `compare` CLI subcommand for two existing images. Align the images and check that their dimensions match before comparing two files. The maps show the magnitude of colour changes. Pigment identification requires independent evidence.
