# 💻 System Requirements / Системные требования

<div align="center">

### 🌐 Language / Язык

**[English](#english)** | **[Русский](#russian)**

</div>

---

<a name="english"></a>
## English

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **Operating System** | Windows 10 (version 1903 or newer) |
| **RAM** | 2 GB |
| **Disk Space** | 100 MB for program |
| **Internet** | Required for data download |
| **Architecture** | x64 (64-bit) |

### Recommended Requirements

| Component | Recommendation |
|-----------|----------------|
| **Operating System** | Windows 11 |
| **RAM** | 4 GB or more |
| **Disk Space** | 1 GB free space |
| **Internet** | Broadband connection |

---

### Dependencies

#### Core Libraries

- **PyQt6** - graphical interface
- **Requests** - downloading data from internet
- **Packaging** - working with program versions

#### System Components

- **Visual C++ Redistributable** - for PyQt6 operation
- **.NET Framework 4.7.2+** - for some Windows functions
- **PowerShell** - for driver scanning

---

### Supported Architectures

#### x64 (64-bit) - Main Support

- Full functionality
- Optimized performance
- Support for all scanning features

#### x86 (32-bit) - Not Supported

---

### Access Rights

#### Regular User

- Program runs without administrator rights
- Settings saved in program folder
- System scanning works in user mode

#### Administrator Rights

- Requested only when launching installers
- Required for installing some drivers
- Not required for main program operation

---

### Network Requirements

#### Internet Connection

- **Required** for first launch
- **Necessary** for downloading programs and drivers
- **Desirable** for data updates

#### Site Access

- `al1ster13.github.io` - program database
- `api.github.com` - update checking
- Official developer websites - for file downloads

#### Ports and Protocols

- **HTTP/HTTPS** (ports 80/443) - for data download
- **DNS** - for domain name resolution
- Proxy server support available

---

### Antivirus Compatibility

#### Recommended Settings

- Add UTILHELP.exe to antivirus exceptions
- Allow access to UHDOWNLOAD folder
- Don't block program network connections

#### Known Issues

- Windows Defender may block some installers
- Kaspersky may slow down system scanning
- Avast may block file downloads

---

### Performance

#### Resource Usage

- **RAM**: 50-100 MB in normal mode
- **CPU**: minimal load when idle
- **Disk**: activity only during scanning and downloading

#### Optimization

- Program automatically caches data
- Background scanning doesn't affect performance
- Lazy loading of images and data

---

### Limitations

#### Functional Limitations

- Scanning works only on Windows
- Some portable programs may not be detected
- Corporate software versions may not be recognized

#### Technical Limitations

- Maximum file size for download: 4 GB
- Maximum simultaneous downloads: 3
- Network request timeout: 30 seconds

---

### Compatibility Check

#### Manual Check

To check compatibility:

1. Make sure you have Windows 10+
2. Check free disk space (minimum 100 MB)
3. Test internet connection
4. Run program as administrator if issues occur

#### Troubleshooting Compatibility

**Windows 7/8.1**
- Program not supported on these systems
- Upgrade to Windows 10 recommended
- Critical errors possible on launch

**Old Windows 10 Versions**
- Minimum version: 1903 (May 2019 Update)
- Update system via Windows Update
- Some features may work unstably

**PyQt6 Issues**
- Install Visual C++ Redistributable 2015-2022
- Check for .NET Framework 4.7.2+

---

<a name="russian"></a>
## Русский

### Минимальные требования

| Компонент | Требование |
|-----------|------------|
| **Операционная система** | Windows 10 (версия 1903 или новее) |
| **Оперативная память** | 2 ГБ |
| **Место на диске** | 100 МБ для программы |
| **Интернет** | Требуется для загрузки данных |
| **Архитектура** | x64 (64-bit) |

### Рекомендуемые требования

| Компонент | Рекомендация |
|-----------|--------------|
| **Операционная система** | Windows 11 |
| **Оперативная память** | 4 ГБ или больше |
| **Место на диске** | 1 ГБ свободного места |
| **Интернет** | Широкополосное подключение |

---

### Зависимости

#### Основные библиотеки

- **PyQt6** - графический интерфейс
- **Requests** - загрузка данных из интернета
- **Packaging** - работа с версиями программ

#### Системные компоненты

- **Visual C++ Redistributable** - для работы PyQt6
- **.NET Framework 4.7.2+** - для некоторых функций Windows
- **PowerShell** - для сканирования драйверов

---

### Поддерживаемые архитектуры

#### x64 (64-bit) - Основная поддержка

- Полная функциональность
- Оптимизированная производительность
- Поддержка всех функций сканирования

#### x86 (32-bit) - Без поддержки

---

### Права доступа

#### Обычный пользователь

- Программа запускается без прав администратора
- Настройки сохраняются в папке программы
- Сканирование системы работает в пользовательском режиме

#### Права администратора

- Запрашиваются только при запуске установщиков
- Необходимы для установки некоторых драйверов
- Не требуются для основной работы программы

---

### Сетевые требования

#### Интернет-соединение

- **Обязательно** для первого запуска
- **Необходимо** для загрузки программ и драйверов
- **Желательно** для обновления данных

#### Доступ к сайтам

- `al1ster13.github.io` - база данных программ
- `api.github.com` - проверка обновлений
- Официальные сайты разработчиков - для загрузки файлов

#### Порты и протоколы

- **HTTP/HTTPS** (порты 80/443) - для загрузки данных
- **DNS** - для разрешения доменных имён
- Возможна работа через прокси-сервер

---

### Совместимость с антивирусами

#### Рекомендуемые настройки

- Добавить UTILHELP.exe в исключения антивируса
- Разрешить доступ к папке UHDOWNLOAD
- Не блокировать сетевые соединения программы

#### Известные проблемы

- Windows Defender может блокировать некоторые установщики
- Kaspersky может замедлять сканирование системы
- Avast может блокировать загрузку файлов

---

### Производительность

#### Использование ресурсов

- **ОЗУ**: 50-100 МБ в обычном режиме
- **ЦПУ**: минимальная нагрузка в простое
- **Диск**: активность только при сканировании и загрузке

#### Оптимизация

- Программа автоматически кэширует данные
- Фоновое сканирование не влияет на производительность
- Ленивая загрузка изображений и данных

---

### Ограничения

#### Функциональные ограничения

- Сканирование работает только на Windows
- Некоторые портативные программы могут не определяться
- Корпоративные версии ПО могут не распознаваться

#### Технические ограничения

- Максимальный размер файла для загрузки: 4 ГБ
- Максимальное количество одновременных загрузок: 3
- Время ожидания сетевых запросов: 30 секунд

---

### Проверка совместимости

#### Ручная проверка

Для проверки совместимости:

1. Убедись что у тебя Windows 10+
2. Проверь свободное место на диске (минимум 100 МБ)
3. Протестируй интернет-соединение
4. Запусти программу от имени администратора если есть проблемы

#### Решение проблем совместимости

**Windows 7/8.1**
- Программа не поддерживается на этих системах
- Рекомендуется обновление до Windows 10
- Возможны критические ошибки при запуске

**Старые версии Windows 10**
- Минимальная версия: 1903 (May 2019 Update)
- Обнови систему через Windows Update
- Некоторые функции могут работать нестабильно

**Проблемы с PyQt6**
- Установи Visual C++ Redistributable 2015-2022
- Проверь наличие .NET Framework 4.7.2+

---

<div align="center">

**[⬅️ Back to Wiki Home](Home)** | **[Next: Installation ➡️](Installation)**

**Documentation updated for UTILHELP 1.1**

Made with ❤️ by [al1ster13](https://github.com/al1ster13)

</div>
