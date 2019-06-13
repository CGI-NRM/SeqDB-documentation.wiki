# create the db (created by the seqdb-app when the seqdb-schema has been created)

1. docker-compose up -d db 
2. docker-compose up -d adminer
3. create schema -> localhost:18080 -> login to 'seqdb_prod'-database with credentials 
4. press the link : seqdb_prod -> 'create schema' -> 'seqdb'
5. docker-compose up -d seqdb
6. add users according to xxx-file



***
use 'adminer' , dockerized, to manage your seqdb.

1. delete from locations;
2. delete from genotypes;
3. delete from alleles;
