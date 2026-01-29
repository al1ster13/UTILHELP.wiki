# Установка UTILHELP

## Системные требования
- Windows 10 или новее
- Python 3.8+ (для запуска из исходников)
- 100 МБ свободного места на диске
- Подключение к интернету (для загрузки данных)

## Способы установки

### Установщик (Рекомендуется)
1. Скачай последнюю версию с [Releases](https://github.com/al1ster13/UTILHELP/releases)
2. Запусти `UTILHELP_Setup_v.exe`
3. Следуй инструкциям установщика
4. Программа по умолчанию будет установлена в `C:\Program Files\UTILHELP`

### Запуск из исходников
```bash
git clone https://github.com/al1ster13/UTILHELP.git
cd UTILHELP
pip install -r requirements.txt
python main.py
