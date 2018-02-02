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
* Создать в корне проекта файл `.env` и прописать там переменные
```
SECRET_KEY = secret_key_site
DJANGO_DEBUG =True
DB_ENGINE=your_engine_db(psycorpg2)
DB_NAME=your_local_db_name
DB_USER=your_local_user_for_local_db
DB_PASSWORD=your_local_pass_for_local_db
DB_HOST=127.0.0.1_or_else
```
* Создать файл в корне проекта `.gigignore` и прописать там `.idea/` и `.env`
* Создать файл requirements.txt для сохранения зависимостей командой `pip freeze > requirements.txt
* Сделать коммит и "запушить" изменения на сервер - `git push -u origin master`.
* Создать приложение внутри Django командой `python manage.py startapp name_app`.
* 

