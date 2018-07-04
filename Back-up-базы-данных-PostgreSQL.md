## 1 Бэкап базы данных:

* Авторизируйся в `heroku cli`:
  * пропиши команду в терминале`heroku login`
  * Введи логин: `Email`
  * Введи пароль: `Password`
* Найди пустую папку твоего проекта на локальной машине, если её нет - подготовь.
  * Создай из терминала директорию **heroku** вне папки проекта - `mkdir heroku` и войти в неё `cd heroku`.
  * Возьми путь из `Dashboard -> Settings -> Info -> Heroku Git URL` и командой `git clone 
https://git.heroku.com/app_name.git` cклонировать пустой репозиторий в папку heroku.
* Войди в папку, которая появится после клонирования. Обычно имя папки совпадает с именем проекта.
* Получи DATABASE_URL: в терминале вбей команду `heroku config:get DATABASE_URL`. В терминале отобразится строка с данными бд. 
  * Пример: `postgres://zszykjlgczqtps:7de6e7e39c83d4f7227a321f7aa2632fef95cc89fb4168fb7698b9579f0712b8@ec2-54-247-187-134.eu-west-1.compute.amazonaws.com:5432/d49pql4r4es94b`
  * Расшифровка: `postgres://<username>:<password>@<host_name>:<port>/<dbname>`
  * Примечание - эти данные можно посмотреть зайдя в dashboard приложения на heroku `Dashboard -> Overview Heroku Postgres -> Settings -> View Credentials`
* Запусти находясь там же в терминале, подставляя свои значения: `pg_dump --host=<host_name> --port=<port> --username=<username> --password --dbname=<dbname> > output.sql`
* В результате ты получишь дамп базы данных в папке гита проекта heroku.

## 2. Подготовка пустой базы данных и загрузка на неё дампа.

* В консоли создай пустую базу данных с шаблоном `template0`: `createdb name_db --template=template0`
* Загрузи дамп базы в пустую созданную базу `psql -d db_name -f output.sql` (команда работает в случае выполнения из под той же директории, где и хранится дамп).

## 3. Миграция базы данных и запуск приложения.

* Настрой settings.py или .env, если используется decouple, прописав имя базы данных, localhost.
* Находясь в папке с проектом, где хранится `manage.py` из под виртуального окружения проекта, запусти команду: `python manage.py makemigrations` и `python manage.py migrate`
* Создай супер юзера для входа в админку: `python manage.py createsuperuser`
База данных встала и согласовалось с твоим проектом, можно продолжать работать.