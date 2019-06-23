# create the db (created by the seqdb-app when the seqdb-schema has been created)

**A)**
1. docker-compose up -d db ( running on OS=debian 9.9 , postgres 9.6)
2. docker-compose up -d adminer (if not 'adminer' go to 'B*)
3. create schema -> localhost:18080 -> login to 'seqdb_prod'-database with credentials 
4. press the link : seqdb_prod -> 'create schema' -> 'seqdb'
5. docker-compose up -d seqdb
6. add users according to xxx-file
7. configure  postgresql.conf.file  (sql-command 'show config_file')
8. file is located -> /var/lib/postgresql/data/postgresql.conf ( look for the row : listen_addresses = '*' )
9. check the settings with the sql-command :

***
`select name,context, unit, setting, boot_val, reset_val from pg_settings where name in ('listen_addresses', 'max_connections','shared_buffers', 'effective_cache_size','work_mem', 'maintenance_work_mem') order by context,name;`


**B)**

1. login to container : docker exec -it shared_seqdb_database bash 
2. psql -d seqdb_prod -U brf 
3. INFO: Revoke privileges for PUBLIC user 
4. seqdb_prod=# REVOKE CONNECT ON DATABASE seqdb_prod FROM PUBLIC; 
5. seqdb_prod=# REVOKE CREATE ON SCHEMA public FROM PUBLIC;
6. INFO: Create schema 
7. seqdb_prod=# CREATE SCHEMA seqdb;
8. insert ...





***
# start up the portal (local machine)
**13 Juni .**
* seqdb_public | # There is insufficient memory for the Java Runtime Environment to continue.
* seqdb_public | # Native memory allocation (mmap) failed to map 184549376 bytes for committing reserved memory.
* seqdb_public | OpenJDK 64-Bit Server VM warning: INFO: os::commit_memory(0x000000078f080000, 184549376, 0) failed; error='Cannot allocate memory' (errno=12)
* seqdb_public | # An error report file with more information is saved as:
* seqdb_public | # //hs_err_pid1.log



***
# Administer the database via 'adminer' or psql

1. use 'adminer' (dockerized)  to manage your seqdb.

or
1. $ installera 'psql' : sudo apt-get install -y postgresql-client
2. $ psql -d seqdb_prod -U brf -h localhost 
3. seqdb_prod=# SET search_path TO seqdb; (connect to the seqdb-schema)
4. seqdb_prod=# \dt (show relations)
5. seqdb_prod=# \q (to quit) 


## remove
1. delete from locations;
2. delete from genotypes;
3. delete from alleles;

***
# test on wrangler.

edit the docker-compose.yml-file
1. set version to '3.0' 
2. change to VIRTUAL_HOST=seqdb-beta.dina-web.net 
3. set the netowork to 'bridge' for db and seqdb
4. network_mode: bridge
 NOTE: postgres-configuration files, postgresql must be available to remote machines ....
5. following **'B'** - creating schema etc.

## docker image

1. apt-get update
2. apt-get install vim


Description:	Debian GNU/Linux 9.9 (stretch)

https://www.cyberciti.biz/faq/how-to-install-setup-postgresql-9-6-on-debian-linux-9/

$ sudo systemctl start postgresql (funkar inte)

https://stackoverflow.com/questions/34918025/how-to-restart-postgresql
service postgresql restart
[warn] No PostgreSQL clusters exist; see "man pg_createcluster" ... (warning).

http://solutions4linux.blogspot.com/2014/09/solving-no-postgresql-clusters-exist.html

1. pg_createcluster 9.6 main --start
2. /etc/init.d/postgresql status
3. /etc/init.d/postgresql restart
4. grep listen /etc/postgresql/9.6/main/postgresql.conf (listen_addresses='*')
5. root@cf62b05a203f:~# vim /etc/postgresql/9.6/main/pg_hba.conf ( host    all             all             0.0.0.0/0               md5)
6. root@cf62b05a203f:~# /etc/init.d/postgresql restart

## troubleshoot
1. ./var/lib/postgresql/data/postgresql.conf ( or this ? -> /etc/postgresql/9.6/main/postgresql.conf )
2. ./var/lib/postgresql/data/pg_hba.conf ( or this? -> /etc/postgresql/9.6/main/pg_hba.conf)
3. check which config with the sql-command.
- add to pg_hba.conf 
3. host    all             all              0.0.0.0/0                       md5
4. host    all             all              ::/0                            md5
5. root@cf62b05a203f:~# /etc/init.d/postgresql restart
6. OBS , it is not enough to just restart postgresql  - you have to restart the container (Manash-memo)

## show all schemas. funkar inte ...
 SELECT schema_name FROM information_schema.schemata;

## alternativ sql-file
* CREATE DATABASE seqdb_prod;
* CREATE USER brf WITH PASSWORD 'brf';
* \connect seqdb_prod;
* create schema seqdb;
* ALTER SCHEMA seqdb OWNER TO brf;

* CREATE TABLE seqdb.testusers
* (
*     id serial NOT NULL,
*     username text NOT NULL,
*     password text NOT NULL,
*     expiration_time timestamp without time zone,
*     account_locked boolean NOT NULL DEFAULT false,
*     CONSTRAINT users_pkey PRIMARY KEY (id),
*     CONSTRAINT users_username_key UNIQUE (username)
* );

ALTER TABLE seqdb.testusers OWNER to brf;

## jämför med detta projekt (18 Juni med Manash)
1. https://github.com/bioatlas/ala-docker/blob/develop/docker-compose.yml#L266-L274 
2. https://github.com/bioatlas/ala-docker/blob/develop/env/layersservice.template
3. https://github.com/bioatlas/ala-docker/blob/develop/postgis/layersdb.sql


***
innehålla i 

SET statement_timeout = 0;
SET lock_timeout = 0;
SET client_encoding = 'UTF8';
SET standard_conforming_strings = off;
SET check_function_bodies = false;
SET client_min_messages = warning;
SET escape_string_warning = off;

SET search_path = public, pg_catalog;

SET default_with_oids = false;

--drop database layersdb;

create database layersdb;

\connect layersdb;

## references
1. https://stackoverflow.com/questions/3602450/where-are-my-postgres-conf-files 
2. https://www.jamescoyle.net/how-to/3019-how-to-change-the-listening-port-for-postgresql-database
3. https://www.postgresql.org/docs/9.6/config-setting.html
4. https://alvinalexander.com/blog/post/postgresql/log-in-postgresql-database
5. https://bosnadev.com/2015/12/15/allow-remote-connections-postgresql-database-server/
6. https://medium.com/better-programming/connect-from-local-machine-to-postgresql-docker-container-f785f00461a7
7. https://www.postgresql.org/docs/9.6/
8. https://www.postgresql.org/docs/9.6/app-pgdump.html (pg_dump and restore ... ) 

## Annat
1. https://medium.com/better-programming/7-habits-of-highly-effective-programmers-563ee3b63f33
2. https://medium.com/better-programming/docker-entrypoint-and-command-f949c5cfb8a6

