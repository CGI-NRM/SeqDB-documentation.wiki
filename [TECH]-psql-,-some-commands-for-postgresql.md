# Case-1 : Drop the database before importing.

1. root@f8d079b388c2:/tmp# `psql -U postgres`
2. postgres=# `drop database seqdb_prod;`
3. postgres=# `create datbase seqdb_prod;`
4. postgres=# `\q`
5. root@f8d079b388c2:/tmp# `psql -U postgres seqdb_prod < seqdb_prod_2019-11-20.sql | tee 20191121.log`
6. root@f8d079b388c2:/tmp# `psql seqdb_prod -U postgres`
7. postgres=# `SET search_path TO seqdb;`
8. postgres=# `select * from accounts;`


***

1. psql -U postgres seqdb_prod
2. seqdb_prod=# SET search_path TO seqdb;
```
SET
seqdb_prod=# \dt
                      List of relations
 Schema |           Name            | Type  |      Owner

```

***

1. `psql -U postgres seqdb_prod`
2. seqdb_prod=# `SET search_path TO seqdb;`
3. seqdb_prod=# `select collectioninfoid, city, decimallatitude, decimallongitude from collectioninfos;`
4. seqdb_prod=#  `seqdb_prod=# \d collectioninfos;`
