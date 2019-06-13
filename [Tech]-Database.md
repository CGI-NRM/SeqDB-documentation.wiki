# create the db (created by the seqdb-app when the seqdb-schema has been created)

1. docker-compose up -d db ( running on OS=debian 9.9 , postgres 9.6)
2. docker-compose up -d adminer
3. create schema -> localhost:18080 -> login to 'seqdb_prod'-database with credentials 
4. press the link : seqdb_prod -> 'create schema' -> 'seqdb'
5. docker-compose up -d seqdb
6. add users according to xxx-file
7. configure  postgresql.conf.file  (sql-command 'show config_file)
8. file is located -> /var/lib/postgresql/data/postgresql.conf
8. check the settings with the sql-command :

`select name,context, unit, setting, boot_val, reset_val `
`from pg_settings`
`where name in ('listen_addresses', 'max_connections','shared_buffers', 'effective_cache_size','work_mem', 'maintenance_work_mem') `
`order by context,name;`



***
use 'adminer' , dockerized, to manage your seqdb.

1. delete from locations;
2. delete from genotypes;
3. delete from alleles;

***

## references
1. https://stackoverflow.com/questions/3602450/where-are-my-postgres-conf-files 
2. https://www.jamescoyle.net/how-to/3019-how-to-change-the-listening-port-for-postgresql-database
3. https://www.postgresql.org/docs/9.6/config-setting.html