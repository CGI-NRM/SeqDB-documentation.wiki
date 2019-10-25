### mysqldump:
1. @docker exec shared_seqdb_database sh -c 'exec mysqldump ${MYSQL_DATABASE} -u${MYSQL_USER} -p${MYSQL_PASSWORD}' > ./db-backup/${MYSQL_DATABASE}_${TS}.sql

### mysqlimport:
1. @docker exec shared_seqdb_database sh -c 'exec mysql -u${MYSQL_USER} -p${MYSQL_PASSWORD} ${MYSQL_DATABASE}' < ./db-backup/seqdb-import.sql

db-import:

1. @docker exec shared_seqdb_database sh -c 'exec mysql  -u${MYSQL_USER} -p${MYSQL_PASSWORD} ${MYSQL_DATABASE}' < ./customization/seqdbweb_2019_03_11_11_13-before_import.sql


docker exec shared_seqdb_database sh -c 'exec mysql seqdbweb -ubrf -pbrf' < ./customization/seqdbweb_2019_03_11_11_13-before_import.sql

$ docker-compose run --rm seqdb bash

2. java -Xmx8g -jar seqdbweb.war -Xmx8g --spring.config.additional-location=./seqdbconfig.yml
3. seqdb-docker$ docker build -t openjdk:ingimar.2 dockerfile

4. docker exec shared_seqdb_database sh -c 'exec mysql -ubrf -pbrf seqdbweb' < ./db-backup/seqdb-import.sql
5. docker exec -i shared_seqdb_databaser mysql -ubrf -pbrf seqdbweb < ./db-backup/seqdb-import_with-settings.sql