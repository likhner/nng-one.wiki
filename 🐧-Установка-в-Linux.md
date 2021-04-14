## Ubuntu

1. Обновляем систему
    ```
    sudo apt-get update && sudo apt-get full-upgrade
    ```
2. Устанавливаем Python
    ```
    sudo apt-get install python3 python3-pip
    ```
3. Скачиваем скрипт
    ```
    wget https://github.com/likhner/nng-one/archive/refs/heads/master.zip
    ```
4. Распаковываем и переходим в папку с ним
    ```
    unzip master.zip && rm master.zip && cd nng-one-master/
    ```
5. Устанавливаем зависимости
    ```
    pip3 install -r requirements.txt
    ```
6. Запускаем скрипт
    ```
    python3 start.py
    ```

## Fedora

1. Обновляем систему
    ```
    sudo dnf upgrade
    ```
2. Устанавливаем Python
    ```
    sudo dnf install python3 python3-pip
    ```
3. Скачиваем скрипт
    ```
    wget https://github.com/likhner/nng-one/archive/refs/heads/master.zip
    ```
4. Распаковываем и переходим в папку с ним
    ```
    unzip master.zip && rm master.zip && cd nng-one-master/
    ```
5. Устанавливаем зависимости
    ```
    pip3 install -r requirements.txt
    ```
6. Запускаем скрипт
    ```
    python3 start.py
    ```

## Arch

1. Обновляем систему
    ```
    sudo pacman -Suy
    ```
2. Устанавливаем Python
    ```
    sudo pacman -S python python-pip
    ```
3. Скачиваем скрипт
    ```
    wget https://github.com/likhner/nng-one/archive/refs/heads/master.zip
    ```
4. Распаковываем и переходим в папку с ним
    ```
    unzip master.zip && rm master.zip && cd nng-one-master/
    ```
5. Устанавливаем зависимости
    ```
    pip install -r requirements.txt
    ```
6. Запускаем скрипт
    ```
    python start.py
    ```