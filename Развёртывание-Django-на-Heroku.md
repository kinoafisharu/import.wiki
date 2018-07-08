## Выполняемые шаги.


### 1. Создание репозитория на Github и синхронизация его с локальным репозиторием в среде разработки PyCharm.

* На главной странице аккаунта Github перейди в **Repositories** .
* Кликни на зелёную кнопку справа **New**.
* В открывшемся меню напиши название репозитория, поставь галочку в Initialize this repository with a README, в списке add .gitignore выбери Python и нажми на зелёную кнопку внизу - **Create Repository**
* Войди в Пайчарм, и по меню File-Settings-Version Control-Git убедись, что у тебя установлен локальный гит-клиент и путь к нему прописан в строке "Путь к гит-клиенту" (можно проверить версию клиента кнопкой "Тест")
* В меню VSC-Checkout...-GitHub выбери тип авторизации по паролю и пропиши свои логин/пароль аккаунта на ГитХабе. В открывшемся после авторизации списке твоих репозиториев выбери созданный только что репозиторий, укажи папку проекта на локалке и клонируй репозиторий кнопкой Clone.
* Убедись, что в папке проекта появились файлы .gitignore и README.MD, измени содержимое ридми и сделай коммит и пуш изменения на ГитХаб. Убедись, что в репозитории на ГитХабе файл ридми изменился. Теперь репозитории синхронизированы.

### 2. Установка и подготовка базы данных PostgreSQL для локальной машины.
* Если postgresql не установлен, установи пакеты:
```
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
```
* Войди в интерактивный сеанс psql `sudo -u postgres psql` для операций с базой данных.
* Создай базу данных - _postgres=#_ `CREATE DATABASE имя_проекта;` - `;` в конце обязательна. (имя проекта будет совпадать с именем базы данных) 
* Создай юзера-админа и пароль базы данных - _postgres=#_  `CREATE USER логин WITH PASSWORD 'пароль_доступа_к_БД';` (для пароля обязательны кавычки).
* Установи следующие модификации базы данных для созданного пользователя:
  * _postgres=#_ `ALTER ROLE логин SET client_encoding TO 'utf8';`
  * _postgres=#_ `ALTER ROLE логин SET default_transaction_isolation TO 'read committed';`
* Предоставь пользователю-админу административные права для созданной базы данных `имя_проекта`
  * _postgres=#_ `GRANT ALL PRIVILEGES ON DATABASE имя_проекта TO логин;`
* Выйди из psql консоли _postgres=#_ `\q`. (так и вводи два символа: обратный слэш и q)
* Примечание: нужно запомнить название базы данных и пароль (без кавычек). Лучше всего напиши самому себе письмо в мейле со значениями логина-пароля и темой "БД проекта такого-то" и полученное письмо сохрани в специальной папке типа "памятки", тогда точно не потеряешь их.

### 3. Развёртывание приложения Django на Heroku.

* Открой терминал из папки с репозиторием.
* Установи приложение `pipenv` командой - `pip3 install pipenv`.
* Создай виртуальное окружение проекта и установи **Django** - `pipenv install --three Django`.
* Перейди в виртуальное окружение - `pipenv shell`. (начало строки в терминале изменит вид)
* Создай проект Django командой - `django-admin startproject имя_джанго_проекта` (оно должно быть расширенным от имени папки проекта, чтобы их не путать)
* Скачай пакет `python decouple` для скрытия чувствительных данных (с паролями и т.п.) в `settings.py` командой `pipenv install python_decouple` - подробнее тут --> [python decouple](https://simpleisbetterthancomplex.com/2015/11/26/package-of-the-week-python-decouple.html)
* Создай в корне джанго-проекта (рядом с manage.py) файл `.env` и запиши в него нижеследующие переменные, указав реальные значения
```
SECRET_KEY=секретный_ключ  # взять из settings.py
DJANGO_DEBUG=True
DB_ENGINE=psycorpg2
DB_NAME=имяБД
DB_USER=логин_админа
DB_PASSWORD=парольБД
DB_HOST=127.0.0.1
```
* Убедись, что в скрытом (CTRL-H откроет скрытые файлы) в папке проекта файле `.gitignore` записаны строки `.idea/`(папка настроек pycharm) и `.env` (файл с чувствительными данными), если их нет - запиши
* Установи модуль `dj-database-url` командой `pipenv install dj-database-url`, который позволяет упрощённо работать с базами данных.
* Создай приложение внутри Django командой `python manage.py startapp имя_приложения`. (Приложение - это часть проекта, например "Auth" (авторизация) или "Main" (главный модуль сайта). Приложения должны быть переносимыми и повторно используемыми, т.е. минимально связанными с текущим проектом.)
* Установи `whitenoise` командой `pipenv install whitenoise`.
* Установи `gunicorn` командой `pipenv install gunicorn` и записать во вновь созданный файл **Procfile** строку:
```
web: gunicorn имя_джанго_проекта.wsgi --log-file -
```
wsgi должен лежать в каталоге имя_джанго_проекта, а этот каталог должен лежать в корне проекта для корректного деплоя на хероку - пример `./имя_джанго_проекта/имя_джанго_проекта.wsgi`- **правильно**; ??? `project_name/project_name/project_name.wsgi` - **не правильно**; ???
* Настрой переменные с чувствительными данными в файле **settings.py**:
```
#добавь в шапку две строки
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
* Пропиши зависимости из .env в `Dashbord -> Settings -> Reveal config app`. За исключением настроек базы данных. (Без этих зависимостей хероку не сможет нормально запустить сайт).
* Настроить автоматическое развертывание в **Heroku** при добалении коммита на GitHub. `Dashbord -> Deploy -> Deployment method - Add GitHub -> Automatic deploys - branch GitHub`.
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
