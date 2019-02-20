**WARNING**: We have tested the following progress in an older DB version. In case you encounter any issues please contact the ARTEMIS team. Feel free to edit this page accordingly.

ATTENTION: First, check that [this file](https://github.com/FORTH-ICS-INSPIRE/artemis/blob/master/other/db/data/restore.sql) has the correct credentials, db name and db.tar location. Make sure that you apply a volume mapping for the file in the postgres container.
```
# stop/exit ARTEMIS
docker-compose down
# start backend container to use for data cleaning
docker run --rm -ti --entrypoint="bash" -v "$(pwd)/postgres-data-current:/tmp/data" artemis_backend
# delete postgres-data folders from within the container
rm -rf /tmp/data/*
# exit the container
Ctrl-c 
# initiate postgres container
docker-compose run postgres
# from new terminal, attach to running container:
docker exec -ti artemis_postgres_run_1 bash
# make the restoration
psql -U <artemis_user> -d <artemis_db> < docker-entrypoint-initdb.d/data/restore.sql
# from new terminal, stop and remove postgres container:
docker stop artemis_postgres_run_1
docker rm artemis_postgres_run_1
# make sure everything is clean
docker-compose down
# start ARTEMIS normally
# ...
```