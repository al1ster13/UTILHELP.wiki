# 📖 User Guide / Руководство пользователя

<div align="center">

### 🌐 Language / Язык

**[English](#english)** | **[Русский](#russian)**

</div>

---

<a name="english"></a>
## English

### Program Interface

#### Main Window

The program consists of 5 main tabs:

- **Programs** - catalog of 20+ popular programs
- **Drivers** - 10+ drivers and system libraries
- **News** - project update history
- **Library** - downloaded files management
- **Settings** - program configuration

---

### 📦 Programs Tab

#### Main Features

- 20+ programs in various categories
- Green checkmark (✓) shows installed programs
- Scan button (⟲) to update status
- Search and filtering by categories
- Favorites - add programs to favorites (♥)

#### How to Use

1. **Browse programs** - scroll through the list or use filters
2. **Search** - enter name in search field (Ctrl+F)
3. **Scanning** - click ⟲ to update installation status (Ctrl+S)
4. **Download** - click "Download" button for desired program
5. **Favorites** - click ♥ to add to favorites

#### Keyboard Shortcuts

- **Ctrl+F** - focus search field
- **Ctrl+S** - scan system for installed programs
- **Ctrl+R** or **F5** - refresh current tab
- **Ctrl+D** - open downloads panel
- **Esc** - close panels and dialogs

---

### 🔧 Drivers Tab

#### Main Features

- 10+ drivers and system libraries
- Automatic detection of installed drivers
- Categories: GPU, CPU, System Libraries and others
- Scan button to update status

#### How to Use

1. **Scanning** - click ⟲ to check installed drivers
2. **View status** - green checkmarks show installed software
3. **Download** - click download button for desired driver
4. **Installation** - run downloaded file with administrator rights

---

### 📰 News Tab

#### Content

- UTILHELP update history
- Changelog with change descriptions
- Information about new features
- Project development plans

---

### 📚 Library Tab

#### Main Features

- Download management in UHDOWNLOAD folder
- Launch installers with one click
- Delete files with confirmation
- Statistics - number and size of files
- Program icons display for easy identification

#### How to Use

1. **View downloads** - all downloaded files displayed in grid
2. **Run installer** - click "Run" for desired file
3. **Delete file** - click "Delete" to remove specific file
4. **Statistics** - top shows file count and total size

#### Download Location

- **Standard mode**: `%APPDATA%\UTILHELP\UTILHELPFILES`
- **Portable mode**: `[Program Folder]\UTILHELPFILES`
- All installers saved with metadata (name, icon, date)

---

### ⚙️ Settings

#### Sidebar Navigation

- **Interface** - appearance settings
- **Files** - temporary files management
- **Updates** - check for new versions
- **About** - information about UTILHELP
- **Contacts** - contact developers

#### Interface

- **Language** - interface language selection (English/Russian)
- **Snowfall** - animated snowflakes on program background
- **Light theme** - switch between dark and light themes
- **Notifications** - enable/disable download and installation notifications
- **Notification sounds** - enable/disable sound alerts for notifications

#### Files

- **Temporary files info** - path and statistics
- **Clean temporary files** - delete cache and temporary data
- **Update databases** - force download data from GitHub

#### Updates

- **Current version** - display installed version
- **Check updates** - search for new versions on GitHub
- **Automatic notifications** - when updates available

---

### 🔍 System Scanning

#### Automatic Scanning

- Starts on program launch
- Background work every 30 minutes
- Results caching for 24 hours
- Saved in data/scan_cache.json

#### Manual Scanning

- ⟲ button on "Programs" and "Drivers" tabs
- Windows registry scanning for programs
- PowerShell commands for drivers
- Results displayed with green checkmarks

#### Algorithm

1. **Programs**: Windows registry scanning (HKLM, HKCU)
2. **Drivers**: PowerShell commands + installed packages analysis
3. **Smart matching**: excluding false positives
4. **Caching**: results saved for quick access

#### Scan Settings

- **Auto-scan**: enabled by default
- **Interval**: 30 minutes
- **Cache duration**: 24 hours
- **Scan on startup**: enabled

---

### 💡 Useful Tips

#### For Effective Use

- Regularly update scan status with ⟲ button
- Use search for quick program finding (Ctrl+F)
- Add frequently used programs to favorites
- Check library before downloading new files
- Clean temporary files in settings to save space
- Use keyboard shortcuts for faster navigation

#### Notifications

- Enable/disable notifications in Interface settings
- Turn off notification sounds if they distract you
- Notifications show download and installation status
- All notifications appear in bottom-right corner

#### Security

- All programs downloaded from official websites
- Installers run with admin rights only when necessary
- Antivirus may block some files - add to exceptions
- Check digital signatures of downloaded files

---

<a name="russian"></a>
## Русский

### Интерфейс программы

#### Главное окно

Программа состоит из 5 основных вкладок:

- **Программы** - каталог из 20+ популярных программ
- **Драйверы** - 10+ драйверов и системных библиотек
- **Новости** - история обновлений проекта
- **Библиотека** - управление скачанными файлами
- **Настройки** - конфигурация программы

---

### 📦 Вкладка "Программы"

#### Основные функции

- 20+ программ в различных категориях
- Зелёная галочка (✓) показывает установленные программы
- Кнопка сканирования (⟲) для обновления статуса
- Поиск и фильтрация по категориям
- Избранное - добавление программ в избранное (♥)

#### Как пользоваться

1. **Просмотр программ** - прокрути список или используй фильтры
2. **Поиск** - введи название в поле поиска (Ctrl+F)
3. **Сканирование** - нажми ⟲ для обновления статуса установки (Ctrl+S)
4. **Скачивание** - нажми кнопку "Скачать" у нужной программы
5. **Избранное** - нажми ♥ чтобы добавить в избранное

#### Горячие клавиши

- **Ctrl+F** - фокус на поле поиска
- **Ctrl+S** - сканирование системы на установленные программы
- **Ctrl+R** или **F5** - обновить текущую вкладку
- **Ctrl+D** - открыть панель загрузок
- **Esc** - закрыть панели и диалоги

---

### 🔧 Вкладка "Драйверы"

#### Основные функции

- 10+ драйверов и системных библиотек
- Автоматическое определение установленных драйверов
- Категории: GPU, CPU, Системные библиотеки и другие
- Кнопка сканирования для обновления статуса

#### Как пользоваться

1. **Сканирование** - нажми ⟲ для проверки установленных драйверов
2. **Просмотр статуса** - зелёные галочки показывают установленное ПО
3. **Скачивание** - нажми кнопку скачивания у нужного драйвера
4. **Установка** - запусти скачанный файл с правами администратора

---

### 📰 Вкладка "Новости"

#### Содержание

- История обновлений UTILHELP
- Changelog с описанием изменений
- Информация о новых функциях
- Планы развития проекта

---

### 📚 Вкладка "Библиотека"

#### Основные функции

- Управление загрузками в папке UHDOWNLOAD
- Запуск установщиков одним кликом
- Удаление файлов с подтверждением
- Статистика - количество и размер файлов
- Отображение иконок программ для удобства

#### Как пользоваться

1. **Просмотр загрузок** - все скачанные файлы отображаются в виде плитки
2. **Запуск установщика** - нажми "Запустить" у нужного файла
3. **Удаление файла** - нажми "Удалить" для удаления конкретного файла
4. **Статистика** - сверху показано количество файлов и общий размер

#### Расположение загрузок

- **Обычный режим**: `%APPDATA%\UTILHELP\UTILHELPFILES`
- **Портативный режим**: `[Папка программы]\UTILHELPFILES`
- Все установщики сохраняются с метаданными (название, иконка, дата)

---

### ⚙️ Настройки

#### Боковая панель навигации

- **Интерфейс** - настройки внешнего вида
- **Файлы** - управление временными файлами
- **Обновления** - проверка новых версий
- **О программе** - информация о UTILHELP
- **Контакты** - связь с разработчиками

#### Интерфейс

- **Язык** - выбор языка интерфейса (Русский/English)
- **Снегопад** - анимированные снежинки на фоне программы
- **Светлая тема** - переключение между темной и светлой темами
- **Уведомления** - включение/выключение уведомлений о загрузках и установках
- **Звуки уведомлений** - включение/выключение звуковых сигналов при уведомлениях

#### Файлы

- **Информация о временных файлах** - путь и статистика
- **Очистка временных файлов** - удаление кэша и временных данных
- **Обновление баз данных** - принудительная загрузка данных с GitHub

#### Обновления

- **Текущая версия** - отображение установленной версии
- **Проверка обновлений** - поиск новых версий на GitHub
- **Автоматические уведомления** - при наличии обновлений

---

### 🔍 Системное сканирование

#### Автоматическое сканирование

- Запуск при старте программы
- Фоновая работа каждые 30 минут
- Кэширование результатов на 24 часа
- Сохранение в data/scan_cache.json

#### Ручное сканирование

- Кнопка ⟲ на вкладках "Программы" и "Драйверы"
- Сканирование реестра Windows для программ
- PowerShell команды для драйверов
- Отображение результатов зелёными галочками

#### Алгоритм работы

1. **Программы**: сканирование реестра Windows (HKLM, HKCU)
2. **Драйверы**: PowerShell команды + анализ установленных пакетов
3. **Умное сопоставление**: исключение ложных срабатываний
4. **Кэширование**: результаты сохраняются для быстрого доступа

#### Настройки сканирования

- **Автосканирование**: включено по умолчанию
- **Интервал**: 30 минут
- **Срок кэша**: 24 часа
- **Сканирование при запуске**: включено

---

### 💡 Полезные советы

#### Для эффективного использования

- Регулярно обновляй статус сканирования кнопкой ⟲
- Используй поиск для быстрого нахождения программ (Ctrl+F)
- Добавляй в избранное часто используемые программы
- Проверяй библиотеку перед скачиванием новых файлов
- Очищай временные файлы в настройках для экономии места
- Используй горячие клавиши для быстрой навигации

#### Уведомления

- Включай/выключай уведомления в настройках интерфейса
- Отключай звуки уведомлений, если они отвлекают
- Уведомления показывают статус загрузки и установки
- Все уведомления появляются в правом нижнем углу

#### Безопасность

- Все программы скачиваются с официальных сайтов
- Установщики запускаются с правами администратора только при необходимости
- Антивирус может блокировать некоторые файлы - добавь в исключения
- Проверяй цифровые подписи скачанных файлов

---

<div align="center">

**[⬅️ Back to Wiki Home](Home)** | **[Next: FAQ ➡️](FAQ)**

**Documentation updated for UTILHELP 1.1**

Made with ❤️ by [al1ster13](https://github.com/al1ster13)

</div>
