## few commands

### version <= 3.32
1. psql -d seqdb_prod -U brf
2. SET search_path TO seqdb; 

### version => 3.35
1. psql -d seqdb_prod -U postgres
2. SET search_path TO seqdb;

list users ('Role name')
1. seqdb_prod=# \du

_result should be these 4_
* `postgres` 
* `seqdb_backup`
* `seqdb_migration`
* `seqdb_webapp`





## more commands found 
[Ingimar-gist](https://gist.github.com/Inkimar/f53348c4451074981158c655ebf02fa9)

## Intro

pg_dump and pg_restore <p>

0. https://www.postgresql.org/docs/9.6/index.html
1. https://www.postgresql.org/docs/9.6/app-pgdump.html
2. https://www.postgresql.org/docs/9.6/app-pgrestore.html 


# backup with pg_dump

- both structure and data:

**note** : a tar-file '-F -t'  AND a sql-file '-F -c'

1. #!/bin/bash
1. source ../env/.env.postgres
1. NOW=`date +"%Y-%m-%d"`
1. TARGET=../db-backup
1. docker exec db sh -c 'exec pg_dump -U ${POSTGRES_USER} -w -F t ${POSTGRES_DB}' > ${TARGET}/${POSTGRES_DB}_${NOW}.sql.tar
1. echo $NOW >> biobackup.log
1. scp ${TARGET}/${MYSQL_DATABASE}_${NOW}.sql biobackup:/backup/SEQDB &>>biobackup.log

# restore
check the name of your container ; either 'shared_db' or 'db'

## 1)  wip
using a tar-file 


0. docker cp seqdb_prod seqdb_prod_2019-06-26.sql.tar shared_db:/tmp
1. docker exec -it shared_db bash 
2. psql -d seqdb_prod -U brf
3. pg_restore -U brf -C -d _seqdb_prod seqdb_prod_2019-06-26.sql.tar_


## 2)
using an sql-file

0. docker cp seqdb_prod_2019-08-29.sql shared_db:/tmp
1. docker exec -it shared_db bash 
2. cd /tmp
3. psql -d seqdb_prod -U brf and 
4. seqdb_prod=# `drop schema seqdb cascade;`
5. seqdb_prod=# `\q`
5. pg_restore -h localhost -p 5432 -U brf -d seqdb_prod -v seqdb_prod_2019-08-29.sql


