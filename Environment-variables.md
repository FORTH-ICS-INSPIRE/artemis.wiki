This page contains information about the env variables set in the [.env file](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/.env).

## Docker specific configs
Prefix for the container name (use only letters and numbers for the project name):
```
COMPOSE_PROJECT_NAME=artemis
```
Current version of the Database; used for migrations:
```
DB_VERSION=8
```
Enabled GUI:
```
GUI_ENABLED=true
```
System version (tags are automatically appended to the containers):
```
SYSTEM_VERSION=release-1.1.0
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
Webapp IP:
```
WEBAPP_HOST=frontend
```
Supervisor IP and PORT:
```
SUPERVISOR_HOST=backend
SUPERVISOR_PORT=9001
```

## Monitor-specific configs
Unique ID to be used for RIPE RIS BGP update streaming (recommended: use ASN)
```
RIS_ID=8522
```

## DB details (used by all containers)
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
Database auto-backup (true or false) and auto-clean (how many hours before to remove) of non-hijack BGP updates:
```
DB_AUTOCLEAN=24 # default: False (no autocleaning, keep everything)
DB_BACKUP=true
```
Characterization of "dormant hijacks (ongoing hijacks that have not been updated within so many hours as the variable states):
```
DB_HIJACK_DORMANT=24 # default: False (no dormant hijack characterization)
```

## Frontend details
Listening address for frontend container (this is mapped from nginx so it can be left as is):
```
MACHINE_IP=0.0.0.0
```
Port where Flask listens to:
```
FLASK_PORT=8000
```
Default credentials for admin user (**WARNING: please change the default ones before deploying!**):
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
RabbitMQ user and password:
```
RABBITMQ_DEFAULT_USER=guest
RABBITMQ_DEFAULT_PASS=guest
```

## Hasura
Enable/Disable hasura CLI:
```
HASURA_CONSOLE=false
```

## Secret Keys
Master password for Hasura (**WARNING: please change the default one before deploying!**):
```
HASURA_SECRET_KEY=@rt3m1s.
```
Secret keys and password salt (**WARNING: please change the default ones before deploying**):
```
JWT_SECRET_KEY=44fe431cdc896ccab691ad0599f4e0a12690ce1ededebe57b825823bc6b4d24f
FLASK_SECRET_KEY=76f8bae45e807865955344c1a58882d38c8ceb4f855f58091642b7d48290af97
SECURITY_PASSWORD_SALT=06a4b397fc7045eac527c2aec3ff46cee5ce30016c760f238c26e79902fe67b6
```

## Notes on decoupling env file from current location
Note that at the current time, it is not advised to move the `.env` file to another folder because it is still an ongoing issue to support external .env files in the docker-compose repository
[docker/compose#6170](https://github.com/docker/compose/issues/6170). However, since we deal with environment variables, you can delete the `.env` file and actually import them through another script that is located somewhere else. if [this issue](https://github.com/docker/compose/pull/6535) gets merged, then you can use a different env file with --env-file. Otherwise, you can run it with something like:
```
env $(cat path/to/env) docker-compose up
```
For more information please check also [this issue](https://github.com/FORTH-ICS-INSPIRE/artemis/issues/96).