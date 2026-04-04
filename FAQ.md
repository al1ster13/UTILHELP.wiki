# ❓ FAQ / Часто задаваемые вопросы

<div align="center">

### 🌐 Language / Язык

**[English](#english)** | **[Русский](#russian)**

</div>

---

<a name="english"></a>
## English

### 🚀 General Questions

<details>
<summary><b>Q: Program won't start</b></summary>

**A:** Check the following:
- Is Windows 10 or newer installed
- Antivirus not blocking (add to exceptions)
- Internet connection available for first launch
- Try running as administrator

</details>

<details>
<summary><b>Q: Program/driver data not loading</b></summary>

**A:** Make sure that:
- Internet connection available
- Access to al1ster13.github.io not blocked
- Firewall not blocking program
- Try restarting program

</details>

<details>
<summary><b>Q: Where are downloaded files stored?</b></summary>

**A:** In the UHDOWNLOAD folder in program directory.

</details>

<details>
<summary><b>Q: Program lags or freezes</b></summary>

**A:** Try:
- Close other resource-intensive programs
- Check free disk space
- Restart program
- Clean temporary files in settings

</details>

---

### 🔍 System Scanning

<details>
<summary><b>Q: How does system scanning work?</b></summary>

**A:** Scanning works as follows:
- Programs scanned through Windows registry
- Drivers detected via PowerShell commands
- Results cached for 24 hours
- Green checkmarks show installed software

</details>

<details>
<summary><b>Q: Installed programs not detected</b></summary>

**A:** This may happen for following reasons:
- Click scan button (⟲) to update
- Portable programs may not be detected
- Check program installed via standard installer
- Some corporate software versions not recognized

</details>

<details>
<summary><b>Q: Scanning works slowly</b></summary>

**A:** To speed up:
- Wait for background scanning to complete
- Results cached and next time will be faster
- Close antivirus temporarily (may slow scanning)

</details>

<details>
<summary><b>Q: False positives during scanning</b></summary>

**A:** Program uses smart algorithms to exclude false positives, but sometimes they're possible. For example:
- Opera may be detected as Opera GX
- Java may show multiple versions
- This is normal system behavior

</details>

---

### 📥 Download and Installation

<details>
<summary><b>Q: Error downloading program</b></summary>

**A:** Try:
- Check internet connection
- Download another program to test
- Disable VPN/proxy temporarily
- Some links may be temporarily unavailable

</details>

<details>
<summary><b>Q: Installer won't run</b></summary>

**A:** Make sure:
- Allowed to run with administrator rights
- File fully downloaded (check size)
- Antivirus not blocking file
- Try downloading again

</details>

<details>
<summary><b>Q: Download interrupted</b></summary>

**A:** Possible causes:
- Unstable internet connection
- Antivirus blocking download
- Insufficient disk space
- Try downloading at different time

</details>

<details>
<summary><b>Q: File downloaded but corrupted</b></summary>

**A:** Recommendations:
- Download file again
- Check file digital signature
- Make sure antivirus didn't modify file
- Try downloading with different browser

</details>

---

### ⚙️ Settings and Data

<details>
<summary><b>Q: Where are program settings stored?</b></summary>

**A:** Settings stored in data/settings.json file in program folder.

</details>

<details>
<summary><b>Q: How to reset settings to factory?</b></summary>

**A:** To reset settings:
1. Close program
2. Delete data/settings.json and data/scan_cache.json files
3. Run program - settings will restore to default

</details>

<details>
<summary><b>Q: Can program be used without internet?</b></summary>

**A:** Partially:
- First launch requires internet to download data
- After that program works offline with cached data
- File downloads require constant internet
- Data updates occur only online

</details>

<details>
<summary><b>Q: How to change download folder?</b></summary>

**A:** In current version, UHDOWNLOAD folder not configurable. All files saved to this folder in program directory.

</details>

<details>
<summary><b>Q: Program takes up a lot of space</b></summary>

**A:** To save space:
- Clean temporary files in settings
- Delete unnecessary downloads from library
- Main program takes about 100 MB
- Most space taken by downloaded files

</details>

---

### 🔄 Updates

<details>
<summary><b>Q: How to update program?</b></summary>

**A:** Update happens like this:
1. Program automatically checks updates on launch
2. Shows notification when new version available
3. Can also check manually in Settings → Updates
4. Download and install new version from GitHub

</details>

<details>
<summary><b>Q: Not receiving update notifications</b></summary>

**A:** Check:
- Internet connection available
- Access to api.github.com not blocked
- Restart program for forced check

</details>

<details>
<summary><b>Q: Error checking updates</b></summary>

**A:** Possible causes:
- No internet or poor connection
- GitHub API temporarily unavailable
- Firewall blocking requests
- Try later

</details>

---

### 🛠️ Development and Technical Support

<details>
<summary><b>Q: How to build program from source?</b></summary>

**A:** Detailed instructions in Development section.

</details>

<details>
<summary><b>Q: How to add new program to catalog?</b></summary>

**A:** Programs loaded from GitHub Pages. To add:
1. Create Issue with suggestion
2. Specify program name and official website
3. Attach logo (PNG, 100x100px)
4. Wait for review

</details>

<details>
<summary><b>Q: How to report a bug?</b></summary>

**A:** To report bug:
1. Create Issue on GitHub
2. Describe problem in detail
3. Specify program version and operating system
4. Attach screenshots if possible

</details>

<details>
<summary><b>Q: Can I suggest new feature?</b></summary>

**A:** Of course! Create Issue with "enhancement" tag and describe:
- What you want to add
- Why it's needed
- How it should work

</details>

---

### 🔒 Security

<details>
<summary><b>Q: Is program safe?</b></summary>

**A:** Yes, program completely safe:
- Open source code on GitHub
- All programs downloaded from official websites
- Contains no viruses or spyware
- Passes Windows Defender check

</details>

<details>
<summary><b>Q: Why does antivirus block program?</b></summary>

**A:** This may happen due to:
- False positive (program is new)
- PyInstaller packaging (antiviruses don't like)
- Program network activity
- Add program to antivirus exceptions

</details>

<details>
<summary><b>Q: What data does program collect?</b></summary>

**A:** Program does NOT collect any personal data:
- Doesn't send user information
- Doesn't collect usage statistics
- Doesn't connect to analytics services
- Only downloads public data from GitHub

</details>

---

### 📞 Getting Help

If you didn't find answer to your question:

- **GitHub Issues** - [create question](https://github.com/al1ster13/UTILHELP/issues)
- **Telegram** - [@UTILHELP](https://t.me/UTILHELP)
- **Email** - utilhelp@yandex.com
- **Wiki** - explore other documentation sections

When contacting, specify:
- Program version (can check in settings)
- Operating system and its version
- Detailed problem description
- Steps to reproduce error
- Screenshots if possible

---

<a name="russian"></a>
## Русский

### 🚀 Общие вопросы

<details>
<summary><b>В: Программа не запускается</b></summary>

**О:** Проверь следующее:
- Установлена ли Windows 10 или новее
- Не блокирует ли антивирус (добавь в исключения)
- Есть ли подключение к интернету для первого запуска
- Попробуй запустить от имени администратора

</details>

<details>
<summary><b>В: Не загружаются данные программ/драйверов</b></summary>

**О:** Убедись что:
- Есть подключение к интернету
- Не блокируется доступ к al1ster13.github.io
- Брандмауэр не блокирует программу
- Попробуй перезапустить программу

</details>

<details>
<summary><b>В: Где хранятся скачанные файлы?</b></summary>

**О:** В папке UHDOWNLOAD в директории программы.

</details>

<details>
<summary><b>В: Программа тормозит или зависает</b></summary>

**О:** Попробуй:
- Закрыть другие ресурсоёмкие программы
- Проверить свободное место на диске
- Перезапустить программу
- Очистить временные файлы в настройках

</details>

---

### 🔍 Сканирование системы

<details>
<summary><b>В: Как работает сканирование системы?</b></summary>

**О:** Сканирование работает следующим образом:
- Программы сканируются через реестр Windows
- Драйверы определяются через PowerShell команды
- Результаты кэшируются на 24 часа
- Зелёные галочки показывают установленное ПО

</details>

<details>
<summary><b>В: Не определяются установленные программы</b></summary>

**О:** Это может происходить по следующим причинам:
- Нажми кнопку сканирования (⟲) для обновления
- Портативные программы могут не определяться
- Проверь что программа установлена через стандартный установщик
- Некоторые корпоративные версии ПО не распознаются

</details>

<details>
<summary><b>В: Сканирование работает медленно</b></summary>

**О:** Для ускорения:
- Подожди завершения фонового сканирования
- Результаты кэшируются и следующий раз будет быстрее
- Закрой антивирус временно (он может замедлять сканирование)

</details>

<details>
<summary><b>В: Ложные срабатывания при сканировании</b></summary>

**О:** Программа использует умные алгоритмы для исключения ложных срабатываний, но иногда они возможны. Например:
- Opera может определяться как Opera GX
- Java может показывать несколько версий
- Это нормальное поведение системы

</details>

---

### 📥 Загрузка и установка

<details>
<summary><b>В: Ошибка при скачивании программы</b></summary>

**О:** Попробуй:
- Проверить подключение к интернету
- Скачать другую программу для проверки
- Отключить VPN/прокси временно
- Некоторые ссылки могут быть временно недоступны

</details>

<details>
<summary><b>В: Установщик не запускается</b></summary>

**О:** Убедись что:
- Разрешил запуск с правами администратора
- Файл полностью скачался (проверь размер)
- Антивирус не блокирует файл
- Попробуй скачать заново

</details>

<details>
<summary><b>В: Скачивание прерывается</b></summary>

**О:** Возможные причины:
- Нестабильное интернет-соединение
- Антивирус блокирует загрузку
- Недостаточно места на диске
- Попробуй скачать в другое время

</details>

<details>
<summary><b>В: Файл скачался, но повреждён</b></summary>

**О:** Рекомендации:
- Скачай файл заново
- Проверь цифровую подпись файла
- Убедись что антивирус не модифицировал файл
- Попробуй скачать с другого браузера

</details>

---

### ⚙️ Настройки и данные

<details>
<summary><b>В: Где хранятся настройки программы?</b></summary>

**О:** Настройки хранятся в файле data/settings.json в папке программы.

</details>

<details>
<summary><b>В: Как сбросить настройки к заводским?</b></summary>

**О:** Для сброса настроек:
1. Закрой программу
2. Удали файлы data/settings.json и data/scan_cache.json
3. Запусти программу - настройки восстановятся по умолчанию

</details>

<details>
<summary><b>В: Можно ли использовать программу без интернета?</b></summary>

**О:** Частично:
- Первый запуск требует интернет для загрузки данных
- После этого программа работает офлайн с кэшированными данными
- Скачивание файлов требует постоянного интернета
- Обновление данных происходит только онлайн

</details>

<details>
<summary><b>В: Как изменить папку загрузок?</b></summary>

**О:** В текущей версии папка загрузок UHDOWNLOAD не настраивается. Все файлы сохраняются в эту папку в директории программы.

</details>

<details>
<summary><b>В: Программа занимает много места</b></summary>

**О:** Для экономии места:
- Очисти временные файлы в настройках
- Удали ненужные загрузки из библиотеки
- Основная программа занимает около 100 МБ
- Большую часть места занимают скачанные файлы

</details>

---

### 🔄 Обновления

<details>
<summary><b>В: Как обновить программу?</b></summary>

**О:** Обновление происходит так:
1. Программа автоматически проверяет обновления при запуске
2. При наличии новой версии показывает уведомление
3. Можно также проверить вручную в Настройки → Обновления
4. Скачай и установи новую версию с GitHub

</details>

<details>
<summary><b>В: Не приходят уведомления об обновлениях</b></summary>

**О:** Проверь:
- Есть ли подключение к интернету
- Не блокируется ли доступ к api.github.com
- Перезапусти программу для принудительной проверки

</details>

<details>
<summary><b>В: Ошибка при проверке обновлений</b></summary>

**О:** Возможные причины:
- Нет интернета или плохое соединение
- GitHub API недоступен временно
- Брандмауэр блокирует запросы
- Попробуй позже

</details>

---

### 🛠️ Разработка и техническая поддержка

<details>
<summary><b>В: Как собрать программу из исходников?</b></summary>

**О:** Подробная инструкция в разделе Development.

</details>

<details>
<summary><b>В: Как добавить новую программу в каталог?</b></summary>

**О:** Программы загружаются с GitHub Pages. Для добавления:
1. Создай Issue с предложением
2. Укажи название программы и официальный сайт
3. Приложи логотип (PNG, 100x100px)
4. Дождись рассмотрения

</details>

<details>
<summary><b>В: Как сообщить об ошибке?</b></summary>

**О:** Для сообщения об ошибке:
1. Создай Issue на GitHub
2. Опиши подробно проблему
3. Укажи версию программы и операционной системы
4. Приложи скриншоты если возможно

</details>

<details>
<summary><b>В: Можно ли предложить новую функцию?</b></summary>

**О:** Конечно! Создай Issue с тегом "enhancement" и опиши:
- Что ты хочешь добавить
- Зачем это нужно
- Как это должно работать

</details>

---

### 🔒 Безопасность

<details>
<summary><b>В: Безопасна ли программа?</b></summary>

**О:** Да, программа полностью безопасна:
- Открытый исходный код на GitHub
- Все программы скачиваются с официальных сайтов
- Не содержит вирусов или шпионского ПО
- Проходит проверку Windows Defender

</details>

<details>
<summary><b>В: Почему антивирус блокирует программу?</b></summary>

**О:** Это может происходить из-за:
- Ложного срабатывания (программа новая)
- Упаковки PyInstaller (антивирусы не любят)
- Сетевой активности программы
- Добавь программу в исключения антивируса

</details>

<details>
<summary><b>В: Какие данные собирает программа?</b></summary>

**О:** Программа НЕ собирает никаких личных данных:
- Не отправляет информацию о пользователе
- Не собирает статистику использования
- Не подключается к аналитическим сервисам
- Только загружает публичные данные с GitHub

</details>

---

### 📞 Получение помощи

Если не нашёл ответ на свой вопрос:

- **GitHub Issues** - [создай вопрос](https://github.com/al1ster13/UTILHELP/issues)
- **Telegram** - [@UTILHELP](https://t.me/UTILHELP)
- **Email** - utilhelp@yandex.com
- **Wiki** - изучи другие разделы документации

При обращении укажи:
- Версию программы (можно посмотреть в настройках)
- Операционную систему и её версию
- Подробное описание проблемы
- Шаги для воспроизведения ошибки
- Скриншоты если возможно

---

<div align="center">

**[⬅️ Back to Wiki Home](Home)** | **[Next: User Guide ➡️](User-Guide)**

**Documentation updated for UTILHELP 1.1**

Made with ❤️ by [al1ster13](https://github.com/al1ster13)

</div>
