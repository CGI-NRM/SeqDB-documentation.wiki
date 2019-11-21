# intro
https://www.postgresql.org/docs/9.1/backup-dump.html

**database is seqdb_prod**


# dump from prod

1. pg_dump -U <user>  'dbname' > outfile
2. pg_dump -U postgres seqdb_prod > seqdb_prod-20191025.sql 

# restore : 

## restore, import to test
1. psql -U <user>  'dbname' < infile
2. psql  -U postgres seqdb_prod < seqdb_prod-20191025.sql 

## restore, verify

0. docker exec -it shared_db bash
1. psql -d seqdb_prod -U postgres
2. SET search_path TO seqdb;
3. select * from seqdb.accounts or (select * from accounts , works if search_path is correct)



# start with org docker-compose.yml, then restart with edited docker-compose.yml

1. add user
2. add account
3. add group -> 'NRM-CGI' -> all 'rights'
4. add specimen collection -> 
