# 📥 Installation Guide / Руководство по установке

<div align="center">

### 🌐 Language / Язык

**[English](#english)** | **[Русский](#russian)**

</div>

---

<a name="english"></a>
## English

### Installation Methods

UTILHELP can be installed in two ways:

1. **Using Installer** (Recommended) - automatic installation with Start menu integration
2. **Portable Version** - run from any folder without installation

---

### Method 1: Using Installer (Recommended)

#### Step 1: Download

1. Go to [Releases](https://github.com/al1ster13/UTILHELP/releases/latest)
2. Download `UTILHELP_Setup_v1.1.exe` (or latest version)
3. Save the file to your Downloads folder

#### Step 2: Run Installer

1. Double-click the downloaded file
2. If Windows SmartScreen appears, click "More info" → "Run anyway"
3. If antivirus blocks, add to exceptions (see [Antivirus Configuration](#antivirus-en))

#### Step 3: Installation Process

1. **Welcome Screen** - Click "Next"
2. **License Agreement** - Read and accept MIT License
3. **Installation Folder** - Choose location (default: `C:\Program Files\UTILHELP`)
4. **Start Menu Folder** - Choose folder name (default: "UTILHELP")
5. **Additional Tasks**:
   - ✅ Create desktop shortcut
   - ✅ Create Start menu entry
6. **Ready to Install** - Click "Install"
7. **Completing Setup** - Click "Finish"

#### Step 4: First Launch

1. Launch UTILHELP from Start menu or desktop
2. Program will download databases on first run (requires internet)
3. Wait for initialization to complete
4. Explore the interface!

---

### Method 2: Portable Version

#### Step 1: Download

1. Go to [Releases](https://github.com/al1ster13/UTILHELP/releases/latest)
2. Download `UTILHELP_Portable_v1.0.zip`
3. Extract to any folder (e.g., USB drive, Desktop)

#### Step 2: Enable Portable Mode

1. Open extracted folder
2. Create empty file named `PORTABLE_MODE.txt`
3. This enables portable mode (settings saved in program folder)

#### Step 3: Run

1. Double-click `UTILHELP.exe`
2. Program will create `data` folder for settings
3. All downloads go to `UHDOWNLOAD` folder

---

### <a name="antivirus-en"></a>Antivirus Configuration

Some antivirus programs may block UTILHELP. This is a false positive.

#### Windows Defender

1. Open **Windows Security**
2. Go to **Virus & threat protection**
3. Click **Manage settings**
4. Scroll to **Exclusions** → **Add or remove exclusions**
5. Click **Add an exclusion** → **Folder**
6. Select UTILHELP installation folder

#### Other Antivirus Programs

- **Kaspersky**: Settings → Threats and Exclusions → Exclusions → Add
- **Avast**: Settings → General → Exclusions → Add Exception
- **AVG**: Settings → Components → Web Shield → Exceptions
- **Norton**: Settings → Antivirus → Scans and Risks → Exclusions

---

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **OS** | Windows 10 (64-bit) | Windows 11 |
| **RAM** | 2 GB | 4 GB |
| **Disk Space** | 100 MB | 500 MB |
| **Internet** | Required for first launch | Broadband |
| **Display** | 1280x720 | 1920x1080 |

---

### Uninstallation

#### If Installed via Installer

1. Open **Settings** → **Apps** → **Installed apps**
2. Find **UTILHELP** in list
3. Click **⋮** → **Uninstall**
4. Follow uninstaller instructions

#### If Using Portable Version

1. Close UTILHELP
2. Delete program folder
3. Delete `UHDOWNLOAD` folder if not needed

---

### Troubleshooting Installation

<details>
<summary><b>Installer won't run</b></summary>

**Solution:**
1. Right-click installer → **Run as administrator**
2. Disable antivirus temporarily
3. Check if you have admin rights
4. Download installer again (may be corrupted)

</details>

<details>
<summary><b>Installation fails with error</b></summary>

**Solution:**
1. Close all running programs
2. Restart computer
3. Run installer as administrator
4. Choose different installation folder
5. Check disk space (need at least 500 MB)

</details>

<details>
<summary><b>Program won't start after installation</b></summary>

**Solution:**
1. Add to antivirus exceptions
2. Check internet connection (required for first launch)
3. Install Visual C++ Redistributable 2015-2022
4. Run as administrator
5. Check Windows Event Viewer for errors

</details>

---

### Next Steps

After successful installation:

1. 📖 Read [User Guide](User-Guide) to learn features
2. ⚙️ Configure [Settings](User-Guide#settings) to your preferences
3. 🔍 Explore [Program Catalog](User-Guide#programs) and [Driver Catalog](User-Guide#drivers)
4. 💬 Join [Telegram Community](https://t.me/UTILHELP)

---

<a name="russian"></a>
## Русский

### Способы установки

UTILHELP можно установить двумя способами:

1. **Через установщик** (Рекомендуется) - автоматическая установка с интеграцией в меню Пуск
2. **Портативная версия** - запуск из любой папки без установки

---

### Способ 1: Через установщик (Рекомендуется)

#### Шаг 1: Загрузка

1. Перейди на страницу [Releases](https://github.com/al1ster13/UTILHELP/releases/latest)
2. Скачай `UTILHELP_Setup_v1.1.exe` (или последнюю версию)
3. Сохрани файл в папку Загрузки

#### Шаг 2: Запуск установщика

1. Дважды кликни на скачанный файл
2. Если появится Windows SmartScreen, нажми "Подробнее" → "Выполнить в любом случае"
3. Если антивирус блокирует, добавь в исключения (см. [Настройка антивируса](#antivirus-ru))

#### Шаг 3: Процесс установки

1. **Экран приветствия** - Нажми "Далее"
2. **Лицензионное соглашение** - Прочитай и прими лицензию MIT
3. **Папка установки** - Выбери расположение (по умолчанию: `C:\Program Files\UTILHELP`)
4. **Папка в меню Пуск** - Выбери имя папки (по умолчанию: "UTILHELP")
5. **Дополнительные задачи**:
   - ✅ Создать ярлык на рабочем столе
   - ✅ Создать запись в меню Пуск
6. **Готов к установке** - Нажми "Установить"
7. **Завершение установки** - Нажми "Готово"

#### Шаг 4: Первый запуск

1. Запусти UTILHELP из меню Пуск или с рабочего стола
2. При первом запуске программа загрузит базы данных (требуется интернет)
3. Дождись завершения инициализации
4. Изучай интерфейс!

---

### Способ 2: Портативная версия

#### Шаг 1: Загрузка

1. Перейди на страницу [Releases](https://github.com/al1ster13/UTILHELP/releases/latest)
2. Скачай `UTILHELP_Portable_v1.0.zip`
3. Распакуй в любую папку (например, на флешку или рабочий стол)

#### Шаг 2: Включение портативного режима

1. Открой распакованную папку
2. Создай пустой файл с именем `PORTABLE_MODE.txt`
3. Это включит портативный режим (настройки сохраняются в папке программы)

#### Шаг 3: Запуск

1. Дважды кликни на `UTILHELP.exe`
2. Программа создаст папку `data` для настроек
3. Все загрузки будут сохраняться в папку `UHDOWNLOAD`

---

### <a name="antivirus-ru"></a>Настройка антивируса

Некоторые антивирусы могут блокировать UTILHELP. Это ложное срабатывание.

#### Windows Defender

1. Открой **Безопасность Windows**
2. Перейди в **Защита от вирусов и угроз**
3. Нажми **Управление настройками**
4. Прокрути до **Исключения** → **Добавление и удаление исключений**
5. Нажми **Добавить исключение** → **Папка**
6. Выбери папку установки UTILHELP

#### Другие антивирусы

- **Kaspersky**: Настройки → Угрозы и исключения → Исключения → Добавить
- **Avast**: Настройки → Общие → Исключения → Добавить исключение
- **AVG**: Настройки → Компоненты → Веб-экран → Исключения
- **Norton**: Настройки → Антивирус → Сканирование и риски → Исключения

---

### Системные требования

| Компонент | Минимум | Рекомендуется |
|-----------|---------|---------------|
| **ОС** | Windows 10 (64-bit) | Windows 11 |
| **ОЗУ** | 2 ГБ | 4 ГБ |
| **Место на диске** | 100 МБ | 500 МБ |
| **Интернет** | Требуется для первого запуска | Широкополосный |
| **Дисплей** | 1280x720 | 1920x1080 |

---

### Удаление программы

#### Если установлена через установщик

1. Открой **Параметры** → **Приложения** → **Установленные приложения**
2. Найди **UTILHELP** в списке
3. Нажми **⋮** → **Удалить**
4. Следуй инструкциям деинсталлятора

#### Если используется портативная версия

1. Закрой UTILHELP
2. Удали папку программы
3. Удали папку `UHDOWNLOAD` если не нужна

---

### Решение проблем установки

<details>
<summary><b>Установщик не запускается</b></summary>

**Решение:**
1. Кликни правой кнопкой на установщик → **Запуск от имени администратора**
2. Временно отключи антивирус
3. Проверь наличие прав администратора
4. Скачай установщик заново (может быть поврежден)

</details>

<details>
<summary><b>Установка завершается с ошибкой</b></summary>

**Решение:**
1. Закрой все запущенные программы
2. Перезагрузи компьютер
3. Запусти установщик от имени администратора
4. Выбери другую папку установки
5. Проверь свободное место на диске (нужно минимум 500 МБ)

</details>

<details>
<summary><b>Программа не запускается после установки</b></summary>

**Решение:**
1. Добавь в исключения антивируса
2. Проверь подключение к интернету (требуется для первого запуска)
3. Установи Visual C++ Redistributable 2015-2022
4. Запусти от имени администратора
5. Проверь журнал событий Windows на наличие ошибок

</details>

---

### Следующие шаги

После успешной установки:

1. 📖 Прочитай [Руководство пользователя](User-Guide) для изучения функций
2. ⚙️ Настрой [Параметры](User-Guide#settings) под свои предпочтения
3. 🔍 Изучи [Каталог программ](User-Guide#programs) и [Каталог драйверов](User-Guide#drivers)
4. 💬 Присоединяйся к [Telegram сообществу](https://t.me/UTILHELP)

---

<div align="center">

**[⬅️ Back to Wiki Home](Home)** | **[Next: User Guide ➡️](User-Guide)**

**Documentation updated for UTILHELP 1.1**

Made with ❤️ by [al1ster13](https://github.com/al1ster13)

</div>
