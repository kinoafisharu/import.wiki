## Выполняемые шаги.


### 1. Создание репозитория на Github.

* На главной странице аккаунта Github перейти в **Repositories** .
* Кликнуть на зелёную кнопку справа **New**.
* В открывшемся меню написать название репозитория и нажать на зелёную кнопку внизу **Create Repository**
* Скопировать адрес репозитория и прописать в Вашем терминале находясь в папке с проектами:
 `git clone https://github.com/user_name/repo_name.git`

### 2. Установка и подготовка базы данных PostgreSQL для локальной машины.
* Если postgresql не установлен, прежде установить пакеты:
```
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
```
* Войти в интерактивный сеанс psql `sudo -u postgres psql` для операций с базой данных.
* Создать базу данных - _postgres=#_ `CREATE DATABASE name_project;` - `;` в конце обязательна.
* Создать юзера и пароль базы данных в целом - _postgres=#_  `CREATE USER project_user WITH PASSWORD 'password_db';` (для пароля обязательны кавычки).
* Установить следующие модификации базы данных для созданного пользователя:
  * _postgres=#_ `ALTER ROLE project_user SET client_encoding TO 'utf8';`
  * _postgres=#_ `ALTER ROLE project_user SET default_transaction_isolation TO 'read committed';`
  * _postgres=#_ `ALTER ROLE project_user SET default_transaction_isolation TO 'read committed';`
* Предоставить пользователю административные права для созданной базы данных `name_project`
  * _postgres=#_ `GRANT ALL PRIVILEGES ON DATABASE name_project TO project_user;`
* Выйти из psql консоли _postgres=#_ `\q`.
* Примечание: запомнить название базы данных и пароль (без кавычек).

### 3. Развёртывание приложения Django на Heroku.

* Оставаясь в консоли, перейти в папку со склонированным репозиторием `cd repo_name`.
* Установить себе приложение `pipenv` командой - `pip3 install pipenv`.
* Создать виртуальное окружение проекта и установить **Django** - `pipenv install --three Django`.
* Перейти в виртуальное окружение - `pipenv shell`.
* Создать проект Django командой - `django-admin startproject name_project`
* Скачать пакет `python decouple` для скрытия чувствительных данных в `settings.py` командой `pipenv install python_decouple` - подробнее тут --> [python decouple](https://simpleisbetterthancomplex.com/2015/11/26/package-of-the-week-python-decouple.html)
* Создать в корне проекта файл `.env` и прописать там переменные
```
SECRET_KEY=secret_key_site  # смотреть в settings.py
DJANGO_DEBUG=True
DB_ENGINE=your_engine_db    # psycorpg2 - для python
DB_NAME=name_project
DB_USER=project_user
DB_PASSWORD=password_db
DB_HOST=127.0.0.1           # либо адрес хоста в интернете (
```
* Создать файл в корне проекта `.gitignore` и прописать там `.idea/`(папка настроек pycharm) и `.env` (файл с чувствительными данными)
* Установить модуль `dj-database-url` командой `pipenv install dj-database-url`, который позволяет упрощённо работать с базами данных.
* Создать приложение внутри Django командой `python manage.py startapp name_app`.
* Установить `whitenoise` командой `pipenv install whitenoise`.
* Установить `gunicorn` командой `pipenv install gunicorn` и записать в **Procfile**:
```
web: gunicorn project_name.wsgi --log-file -
```
wsgi должен лежать в каталоге project_name, а этот каталог должен лежать в корне проекта для корректного деплоя на хероку - пример `./project_name/project_name.wsgi`- **правильно**; `project_name/project_name/project_name.wsgi` - **не правильно**; 
* Настроить переменные с чувствительными данными **settings.py**:
```
#добавить в шапку
import dj_database_url
from decouple import config, UndefinedValueError

SECRET_KEY = config('SECRET_KEY')
# и т.д. все переменные которые есть в файл .env

DATABASES = {'default': {}}                                                                 
try:                                      
    DATABASES = {                                                
        'default': {                                             
                    'ENGINE': config('DB_ENGINE'),               
                    'NAME': config('DB_NAME'),                   
                    'USER': config('DB_USER'),                   
                    'PASSWORD': config('DB_PASSWORD'),           
                    'HOST': config('DB_HOST'),                   
                    'PORT': '5432',                              
            #'OPTIONS': {                                        
            #    'init_command': 'SET innodb_strict_mode=1',     
            #    'init_command': "SET sql_mode='STRICT_TRANS_TABL
            #},                                                  
        }                                                        
    }                                                            
except UndefinedValueError:                                      
    db_from_env = dj_database_url.config()                       
    DATABASES['default'].update(db_from_env) 

# Добавляем name_app в INSTALLED_APPS
INSTALLED_APPS = [
    ...
    'name_app',
]

# Добавляем whitenoise в MIDDLEWARE
MIDDLEWARE = [
    'whitenoise.middleware.WhiteNoiseMiddleware',
    ...
]

# Добавляем переменные для работы со статикой и медиа
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
                                                                               
# Static files (CSS, JavaScript, Images)                                       
# https://docs.djangoproject.com/en/2.0/howto/static-files/                    
                                                                               
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')                            
STATIC_URL = '/static/'                                                        
                                                                               
                                                                               
# Extra places for collectstatic to find static files.                         
STATICFILES_DIRS = (                                                           
    os.path.join(BASE_DIR, 'static'),                                          
)                                                                              
                                                                               
# Simplified static file serving.                                              
# https://warehouse.python.org/project/whitenoise/                             

```
* Создать файл requirements.txt для сохранения зависимостей командой `pip freeze > requirements.txt`.
* Сделать коммит и "запушить" изменения на сервер - `git push -u origin master`.
* Настроить автоматическое развертывание в **Heroku** при добалении коммита на GitHub. `Dashbord -> Deploy -> Deployment method - Add GitHub -> Automatic deploys - brancg GitHub`.
* После первого деплоя, автоматически подключится база данных и предоставится доступ.(см. `Dashbord -> Settings`)
* Скачать heroku cli - `wget -qO- https://cli-assets.heroku.com/install-ubuntu.sh | sh`.
* Зайти в хероку - `heroku login` ввести свои данные.
* Создать из терминала директорию **heroku** вне папки проекта - `mkdir heroku` и войти в неё `cd heroku`.
* Взять путь из `Dashboard -> Settings -> Info -> Heroku Git URL` и командой `git clone https://git.heroku.com/app_name.git` cклонировать пустой репозиторий в папку heroku.
* Зайти в папку с репозиторием `app_name` прописать `heroku run bash`.
* Зайти в папку проекта и сделать `python manage.py migrate`.
* Создать суперюзера для входа в админ-панель - `django-admin createsuperuser` система запросит имя, email, пароль. необходимо их запомнить для будущего первого входа через интерфейс.
* Дождаться развёртывания приложения.

Минимальный путь развёртывания нового приложения через [Heroku](https://www.heroku.com/) закончен. Поздравляю!

