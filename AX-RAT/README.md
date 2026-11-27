# AX-RAT.

AX-RAT - это Remote Administration Tool (RAT) для операционных систем Windows, AX-RAT был написан на чистом Python и предназначен для удаленного управления компьютером.

## Дисклеймер.

Внимание! Автор данного кода не несет ответственности за любые последствия от ее прочтения. Все материалы
предоставлены в исключительно образовательных целях!

## Установка.

1. Перейдите в директорию проекта:

```bash
cd AX-RAT
```

2. Перейдите в директорию libs:

Для начала работы с ратником откройте файл `config.py` и вставьте свой TOKEN и ID.

```python
TOKEN = "" # GET TOKEN --> tme.to/BotFather
ID = "" # GET ID --> tme.to/my_id_bot
```

3. Перейдите в директорию проекта и запустите `compile.bat`.

4. Когда вы увидите в консоли сообщение, 
```bash 
INFO: Building EXE from EXE-00.toc completed successfully.
Для продолжения нажмите любую клавишу . . .
```
закройте консоль, нажав на любую клавишу. 

5. Перейдите в папку `dist/` и запустите файл `AX-RAT.exe` на целевом устройстве (Жертва).

6. Когда жертва откроет ратника, вы получите уведомление от вашего бота "Жертва подключилась".

## Функции.

<pre>
Commands:

/help - Отправка всех доступных комманд.
/reboot - Перезагрузить клиентский ПК.
/shutdown - Выключить клиентский ПК.
/drivers - Все драйвера ПК.
/kill - Убить системную задачу.
/sysinfo - Основная информация о системе.
/tasklist - Все системные задачи.
/monitors - Получить список мониторов.
/turnoff_mon - Выключить монитор.
/turnon_mon - Включить монитор.
/volumeup - Увеличить громкость до 100%.
/volumedown - Уменьшить громкость до 0%.
/sendmessage - Отправить сообщение с текстом.
/setwallpaper - Изменить обой.
/open_link - Открыть ссылку в браузере.
/pwd - Получить текущий рабочий каталог.
/cd - Изменить каталог.
/dir - Получить все файлы текущего каталога.
/makedir - Создать директорию.
/rmdir - Удалить директорию.
/rmfile - Удалить файл.
/searchfile - Искать файл в системе.
/screenshot- Скриншот.
/chrome - Все данные Хрома.
/webcam_snap - Сделать фото с веб-камеры.
/shell - Cmd.exe
/download - Cкачать файл.
/geolocate - Получить примерное местонахождение жертвы.
/keylogger_start - Запустить Keylogger.
/send_logs_keylogger - Отправить логи кейлоггера.
/keylogger_stop - Остановить Keylogger.
/audio - Запись аудио с пк жертвы.
/disablekeyboard - Отключить клавиатуру.
/enablekeyboard - Включить клавиатуру, Работает багом иногда не включает клавитуру...
/disablemouse - Отключить мышку.
/enablemouse - Включить мышку.
/clipboard - Посмотреть буфер обмена.
/alt_f4 - Закрыть окно.
/runprogramm - Запустить программу.
/voice - Если ты скинешь мне голосовое сообщение я открою его у жертвы
</pre>


## Мы используем следующие библиотеки в AX-RAT

- **psutil** - Psutil - это библиотека для языка программирования Python, которая позволяет получать информацию о системе и процессах, работающих на ней.
- **ctypes** - Ctypes - это библиотека для языка программирования Python, которая позволяет вызывать функции и использовать переменные, определенные в библиотеках на языке C. 
- **pyaudio** - Pyaudio - это библиотека для языка программирования Python, которая позволяет записывать и воспроизводить звуковые файлы. 
- **keyboard** - Keyboard - это библиотека для языка программирования Python, которая позволяет перехватывать и обрабатывать нажатия клавиш на клавиатуре.
- **pyperclip** - Pyperclip - это библиотека для языка программирования Python, которая позволяет копировать и вставлять текст в буфер обмена операционной системы.
- **pyautogui** - Pyautogui - это библиотека для языка программирования Python, которая позволяет автоматизировать действия на компьютере, такие как нажатия клавиш, перемещение мыши, скроллинг и другие действия.
- **pynput** - Pynput - это библиотека для языка программирования Python, которая позволяет перехватывать и обрабатывать действия пользователя на компьютере, такие как нажатия клавиш, перемещение мыши и другие действия.

- **PIL.ImageGrab** - ImageGrab - это модуль для языка программирования Python, который позволяет получать изображения с экрана компьютера. 

- **win32com** - Win32com - это модуль для языка программирования Python, который позволяет взаимодействовать с приложениями Windows, используя COM-интерфейсы.

- **pycaw** - Pycaw - это модуль для языка программирования Python, который позволяет управлять звуком на компьютере.

- **aiogram** - Aiogram - это библиотека для языка программирования Python, которая позволяет создавать ботов для мессенджера Telegram.

## Лицензия.

<pre>
MIT License

Copyright (c) 2023 AXIVE

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
</pre>
