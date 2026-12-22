# qManager

Программа для Windows, которая разбирает сканы АКФК (актов карантинного фитосанитарного контроля): делит общий скан на отдельные акты, называет файлы по номерам контейнеров и раскладывает их по папкам согласно реестру.

## Что умеет

- **Разделение.** Режет общий скан на отдельные PDF. Границей служит зелёная страница между актами; порог зелёного настраивается.
- **Переименование.** Распознаёт номер контейнера на скане (Tesseract OCR) и называет файл этим номером.
- **Раскладка.** Распределяет файлы по папкам согласно реестру и при необходимости объединяет документы по юнитам.

Вкладка Playwright в программе пока пустая: автоматизация работы с порталом ещё в разработке.

## Установка

Нужна Windows 10 или 11, x64. Скачайте `qManagerSetup.exe` из [последнего релиза](https://github.com/Factiosi/qManager/releases/latest) и запустите.

## Запуск из исходников

Нужен Python 3.10. Poppler и Tesseract уже лежат в `vendor/`.

```powershell
git clone https://github.com/Factiosi/qManager.git
cd qManager
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python start.py
```

## Сборка

```bash
python -m nuitka --standalone --windows-console-mode=disable --enable-plugin=pyside6 --windows-icon-from-ico=src/resources/Icon.ico --include-data-dir=src/resources=src/resources --include-data-dir=vendor=vendor --include-package=googleapiclient --include-package=google.oauth2 --output-dir=dist --output-filename=qManager.exe start.py
```

Установщик собирается в Inno Setup из `installer.iss`.

## Лицензия

GPLv2, см. [`LICENSE`](LICENSE).
