1. [Скачайте](https://www.python.org/downloads/windows/) с официального сайта последнюю версию Python 3 **(требуется минимум Windows 8)**
2. Запустите скаченный установочный файл
3. Во время установки
    1. На первом этапе ставим галочку напротив `Add Python 3.* to PATH`, `Install launcher for all users (recomended)` и выбираем `Customize installation`

        ![](https://raw.githubusercontent.com/likhner/nng-one/master/.github/IMAGES/WIKI/Windows-1.png)

    2. На втором этапе убираем галочки с `Documentation`, `td/tk and IDLE`, `Python test suite` и ставим напротив всего остального

        ![](https://raw.githubusercontent.com/likhner/nng-one/master/.github/IMAGES/WIKI/Windows-2.png)

    3. На третьем этапе убираем галочку с `Download debugging symbols`, `Download debug binaries (requires VS 2017 or later)` и ставим напротив всего остального

        ![](https://raw.githubusercontent.com/likhner/nng-one/master/.github/IMAGES/WIKI/Windows-3.png)

    4. Здесь выбираем `Disable path length limit` и закрываем установщик

        ![](https://raw.githubusercontent.com/likhner/nng-one/master/.github/IMAGES/WIKI/Windows-4.png)

4. После установки скачиваем последнюю версию скрипта, распаковываем его в папку, после чего будучи в открытой папке в верхнем меню проводника выбираем `Файл` и потом `Запустить Windows PowerShell`

    ![](https://raw.githubusercontent.com/likhner/nng-one/master/.github/IMAGES/WIKI/Windows-5.png)

5. Будучи в PowerShell
    1. Устанавливаем зависимости для запуска
        ```
        pip3 install -r requirements.txt
        ```
    2. Запускаем скрипт
        ```
        python3 start.py
        ```