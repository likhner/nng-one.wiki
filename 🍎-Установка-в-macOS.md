1. Устанавливаем pyenv
    ``` bash
    git clone https://github.com/pyenv/pyenv.git ~/.pyenv
    ```
2. Применяем переменные сред
    1. Для bash
        ``` bash
        echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
        echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
        echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
        ```
    2. Для zsh
        ``` zsh
        echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
        echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
        echo 'eval "$(pyenv init -)"' >> ~/.zshrc
        ```
3. Перезапускаем оболочку
    ```
    exec "$SHELL"
    ```
4. Устанавливаем последнюю версию Python 
    ```
    pyenv install 3.?.?
    ```
    (_вместо `3.?.?` — подставьте номер последней версии с [официального сайта](https://www.python.org/downloads/mac-osx/)_)
5. Выбираем по умолчанию установленную версию Python
    ```
    pyenv global 3.?.?
    ```
    (_вместо `3.?.?` — подставьте номер установленной версии_)
6. Скачиваем репозиторий
    ```
    git clone https://github.com/likhner/nng-one.git ~/nng-one
    ```
7. Переходим в скачанный репозиторий 
    ```
    cd ~/nng-one
    ```
8. Устанавливаем зависимости для запуска
    ```
    pip3.? install -r requirements.txt
    ```
    (_вместо `3.?` — подставьте номер установленной версии Python_)
9. Запускаем скрипт
    ```
    python3.? start.py
    ```
    (_вместо `3.?` — подставьте номер установленной версии Python_)