## Выполняемые шаги.


### 1. Создание репозитория на Github.

* На главной странице аккаунта Github перейти в **Repositories** .
* Кликнуть на зелёную кнопку справа **New**.
* В открывшемся меню написать название репозитория и нажать на зелёную кнопку внизу **Create Repository**
* Скопировать адрес репозитория и прописать в Вашем терминале находясь в папке с проектами:
 `git clone https://github.com/user_name/repo_name.git`

### 2. Развёртывание приложения Django.

* Оставаясь в консоли, перейти в папку со склонированным репозиторием `cd repo_name`.
* Установить себе приложение `pipenv` командой - `pip install pipenv`.
* Создать виртуальное окружение проекта и установить **Django** - `pipenv install Django`.
* Перейти в виртуальное окружение - `pipenv shell`.
* Создать проект Django командой - `django-admin startproject name_project`
* Скачать пакет `python decouple` для скрытия чувствительных данных в `settings.py` командой `pipenv install python_decouple` - подробнее тут --> [python decouple](https://simpleisbetterthancomplex.com/2015/11/26/package-of-the-week-python-decouple.html)
* 

