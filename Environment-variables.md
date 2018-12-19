## Docker specific configs (use only letters and numbers for the project name)
Prefix for the container names:
```
COMPOSE_PROJECT_NAME=artemis
```
Current version of the Database; used for migrations:
```
DB_VERSION=6
```

## Global configs
Postgrest container IP and PORT (containers have their name as hostname):
```
POSTGREST_HOST=postgrest
POSTGREST_PORT=3000
```
RabbitMQ IP:
```
RABBITMQ_HOST=rabbitmq
```
Postgres IP:
```
POSTGRES_HOST=postgres
```
Webapp IP and PORT:
```
WEBAPP_HOST=frontend
FLASK_PORT=8000
```
Supervisor IP and PORT:
```
SUPERVISOR_HOST=backend
SUPERVISOR_PORT=9001
```

## DB connection details (used by all containers)
Database IP and PORT:
```
DB_HOST=postgres
DB_PORT=5432
```
Default DB name, user, pass and schema:
```
DB_NAME=artemis_db
DB_USER=artemis_user
DB_PASS=Art3m1s
DB_SCHEMA=public
```

## Frontend details
Artemis version:
```
SYSTEM_VERSION=1.0
```
Listening address for frontend container (this is mapped from nginx so it can be left as is):
```
MACHINE_IP=0.0.0.0
```
Default credentials for admin user:
```
ADMIN_USER=admin
ADMIN_PASS=admin123
ADMIN_EMAIL=admin@admin
```
Javascript Script version to avoid browser caching:
```
JS_VERSION=0.1.0
```

## Rabbitmq
RabbitMQ user and password (WARNING: if you change you should update the connection credentials in source code):
```
RABBITMQ_DEFAULT_USER=guest
RABBITMQ_DEFAULT_PASS=guest
```

## Hasura
Enable/Disable hasura CLI page:
```
HASURA_CONSOLE=false
```

## Secret Keys
Master password for Hasura:
```
HASURA_SECRET_KEY=@rt3m1s.
```
Secret keys and password salt (WARNING: please change the default ones before deploying):
```
JWT_SECRET_KEY=44fe431cdc896ccab691ad0599f4e0a12690ce1ededebe57b825823bc6b4d24f
FLASK_SECRET_KEY=76f8bae45e807865955344c1a58882d38c8ceb4f855f58091642b7d48290af97
SECURITY_PASSWORD_SALT=06a4b397fc7045eac527c2aec3ff46cee5ce30016c760f238c26e79902fe67b6
```