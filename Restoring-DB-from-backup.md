**WARNING**: We have tested the following progress in an older DB version. In case you encounter any issues please contact the ARTEMIS team. Feel free to edit this page accordingly.
```
# stop/exit ARTEMIS
# ...
docker run --rm -ti --entrypoint="bash" -v "$(pwd)/postgres-data-current:/tmp/data" artemis_backend
# delete postgres-data folders from within the container
rm -rf /tmp/data/*
# exit the container
Ctrl-c 
docker-compose run postgres
# from new terminal:
docker exec -ti artemis_postgres_run_1 bash
psql -U <artemis_user> -d <artemis_db> < docker-entrypoint-initdb.d/data/restore.sql
# from new terminal:
docker stop artemis_postgres_run_1
docker rm artemis_postgres_run_1
# start ARTEMIS normally
# ...
```