# intro
https://www.postgresql.org/docs/9.1/backup-dump.html

1. psql -d seqdb_prod -U postgres
2. SET search_path TO seqdb;

database is seqdb_prod


# dump from prod

1. pg_dump -U <user>  'dbname' > outfile
2. pg_dump -U postgres seqdb_prod > seqdb_prod-20191025.sql 

# restore : 

## restore, import to test
1. psql -U <user>  'dbname' < infile
2. psql  -U postgres seqdb_prod < seqdb_prod-20191025.sql 

## restore, verify

