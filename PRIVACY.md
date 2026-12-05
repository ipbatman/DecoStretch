# Privacy / Конфиденциальность DecoStretch

## English

DecoStretch processes photographs locally on the user's computer. Image processing, statistical analysis, validation and reports use local files; CPU processing does not require an Internet connection.

Network operations in the application and installer:

- Manual update checking queries the official GitHub releases endpoint when configured. Version checking does not upload images.
- The support button opens the Boosty donation page in the user's browser.
- The optional CUDA installation task may download CuPy, NVIDIA components and their dependencies via pip. Existing compatible shared CUDA packages may be reused or checked during installation.

The application stores language preferences, local logs, temporary disk-backed image arrays and files explicitly exported by the user. Logs can contain file paths, processing parameters, environment details and error messages. Research reports may include filenames, pixel hashes, statistics, timing and processing settings. Those files remain local unless the user chooses to share them.

Local paths:

- `%LOCALAPPDATA%\DecoStretch` — preferences and application logs.
- `%ProgramData%\DecoStretch\logs` — installation, uninstallation and CUDA logs.
- `%ProgramData%\DecoStretch\pip-cache` — cache for optional GPU package installation.
- `%CommonProgramFiles%\DecoStretch\CUDA12-py312-x64` — shared optional CUDA packages.
- System temporary directory — disk-backed arrays while working with large images.

The installer requests administrator permission for installation and shared GPU components. Ordinary photo processing is intended to run under the current user account. Contact: ipbatman69@gmail.com.

## Русский

DecoStretch обрабатывает фотографии локально на компьютере пользователя. Обработка снимков, статистический анализ, валидация и формирование отчётов выполняются с локальными файлами. Для обработки на CPU интернет не требуется.

Сетевые операции программы и установщика:

- Ручная проверка обновлений обращается к официальному разделу релизов GitHub при наличии соответствующей настройки. Фотографии при проверке версии не отправляются.
- Кнопка поддержки открывает страницу Boosty в браузере пользователя.
- Необязательная установка CUDA может загружать CuPy, компоненты NVIDIA и их зависимости через pip. Совместимые ранее установленные компоненты могут повторно использоваться или проверяться установщиком.

Программа сохраняет языковые настройки, локальные журналы, временные дисковые массивы и явно экспортированные пользователем файлы. Журналы могут содержать пути к файлам, параметры обработки, сведения о среде и ошибки. Научные отчёты могут включать имена файлов, контрольные суммы пикселей, статистику, время и настройки. Эти файлы остаются локальными, пока пользователь сам не передаст их другим лицам.

Локальные каталоги:

- `%LOCALAPPDATA%\DecoStretch` — настройки и журналы приложения.
- `%ProgramData%\DecoStretch\logs` — журналы установки, удаления и CUDA.
- `%ProgramData%\DecoStretch\pip-cache` — кэш необязательных GPU-пакетов.
- `%CommonProgramFiles%\DecoStretch\CUDA12-py312-x64` — общие компоненты CUDA.
- Системный временный каталог — дисковые массивы при работе с крупными изображениями.

Для установки приложения и общих GPU-компонентов требуются права администратора. Обычная обработка снимков рассчитана на работу от имени текущего пользователя. Для связи: ipbatman69@gmail.com.
