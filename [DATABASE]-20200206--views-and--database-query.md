`
select ta.genus,ta.species, c.province,c.city, c.decimallatitude, c.decimallongitude, s.otherids, s.sex 
from specimens s, collectioninfos c,taxonomys ta, identifications i
where c.collectioninfoid=s.collectioninfoid
and ta.taxonomyid=i.taxonomyid;
`

```
genus      |    species     |        province         |       city       | decimallatitude | decimallongitude |        otherids         |  sex  
----------------+----------------+-------------------------+------------------+-----------------+------------------+-------------------------+-------
 Ursus          | arctos         | Västernorrland          | Örnsköldsvik     |         63.9055 |          18.1664 | NRM-CGI-011453|BI406491 | Hona
 Ursus          | arctos         | Västernorrland          | Örnsköldsvik     |         63.9055 |          18.1664 | NRM-CGI-011453|BI406491 | Hona
 Ursus          | arctos         | Västernorrland          | Örnsköldsvik     |         63.9055 |          18.1664 | NRM-CGI-011453|BI406491 | Hona

```

***

`
SELECT t3.otherids, t1.genus, t1.species, t2.identificationid, t3.sex,t4.city,t4.region,t4.province,t4.country,t4.decimallatitude,t4.decimallongitude
FROM taxonomys t1 
inner join identifications t2 on t1.taxonomyid=t2.taxonomyid 
inner join specimens t3 on t2.specimenid=t3.specimenid 
inner join collectioninfos t4 on t3.collectioninfoid=t4.collectioninfoid;
`
<p> 
Ska bli 1353 rader

```
        otherids         |     genus      |    species     | identificationid |  sex  |       city       | region |        province         | country | decimallatitude | decimallongitude 
-------------------------+----------------+----------------+------------------+-------+------------------+--------+-------------------------+---------+-----------------+------------------
 NRM-CGI-011453|BI406491 | Ursus          | arctos         |                1 | Hona  | Örnsköldsvik     |        | Västernorrland          |         |         63.9055 |          18.1664
 NRM-CGI-011456|BI406568 | Ursus          | arctos         |                2 | Hona  | Örnsköldsvik     |        | Västernorrland          |         |         63.5202 |          17.3283

```

***
# CREATE a view (missing commonname)

```
CREATE view vw_public AS SELECT t3.otherids, t1.genus, t1.species, t2.identificationid, t3.sex,t4.city,t4.region,t4.province,t4.country,t4.decimallatitude,t4.decimallongitude
FROM taxonomys t1 
inner join identifications t2 on t1.taxonomyid=t2.taxonomyid 
inner join specimens t3 on t2.specimenid=t3.specimenid 
inner join collectioninfos t4 on t3.collectioninfoid=t4.collectioninfoid;
```

## SELECT from view
`select count(*) from vw_public;` 

<p> 
Ska bli 1353 poster

## SELECT from view with condition

`select * from vw_public where species='arctos';`

`select count(*) from vw_public where species='arctos';`

<p> 
Ska bli 480 poster

***

# CREATE the view 'vw_public_2' (with taxonomys.commonname and specimens.restricted)

```
CREATE view vw_public_2 AS SELECT t3.otherids, t1.genus, t1.species, t1.commonname, t2.identificationid,t3.restricted, t3.sex,t4.city,t4.region,t4.province,t4.country,t4.decimallatitude,t4.decimallongitude
FROM taxonomys t1 
inner join identifications t2 on t1.taxonomyid=t2.taxonomyid 
inner join specimens t3 on t2.specimenid=t3.specimenid 
inner join collectioninfos t4 on t3.collectioninfoid=t4.collectioninfoid;
```

## SELECT * FROM seqdb.vw_public_2;

```
otherids         |     genus      |    species     | commonname | identificationid | restricted |  sex  |       city       | region |        province         | country | decimallatitude | decimall
ongitude 
-------------------------+----------------+----------------+------------+------------------+------------+-------+------------------+--------+-------------------------+---------+-----------------+---------
---------
 NRM-CGI-011453|BI406491 | Ursus          | arctos         |            |                1 |            | Hona  | Örnsköldsvik     |        | Västernorrland          |         |         63.9055 |         
 18.1664
 NRM-CGI-011456|BI406568 | Ursus          | arctos         |            |                2 |            | Hona  | Örnsköldsvik     |        | Västernorrland          |         |         63.5202 |         
 17.3283
 NRM-CGI-011454|BI666666 | Ursus          | arctos         |            |                3 |            | Hane  | Örnsköldsvik     |        | Västernorrland          |         |         63.4424 |         
 18.9939
 NRM-CGI-011455|BI406640 | Ursus          | arctos         |            |                4 |            | Hane  | Kramfors         |        | Västernorrland          |         |         63.0939 |         
 18.0959
```

##  SELECT * from seqdb.vw_public_2 where species='arctos';


***

# COPY table to CSV-file
```
 COPY (SELECT * from vw_public_2 ) TO '/tmp/vw_public_db.csv' DELIMITER ',' CSV HEADER;
```

*** 
# CREATE VIEW vw_public3 (with year+month+day)

```
CREATE view vw_public3 AS  SELECT t3.otherids, t1.genus, t1.species, t1.commonname, t2.identificationid,t3.restricted, t3.sex,t4.year,t4.month,t4.day, t4.city,t4.region,t4.province,t4.country,t4.decimallatitude,t4.decimallongitude
FROM taxonomys t1 
inner join identifications t2 on t1.taxonomyid=t2.taxonomyid 
inner join specimens t3 on t2.specimenid=t3.specimenid 
inner join collectioninfos t4 on t3.collectioninfoid=t4.collectioninfoid;
```

## select count(*) from vw_public3;
1352

## select * from vw_public3;


```
otherids         |     genus      |    species     | commonname | identificationid | restricted |  sex  | year | month | day |       city       | region |        province         | country | decim
allatitude | decimallongitude 
-------------------------+----------------+----------------+------------+------------------+------------+-------+------+-------+-----+------------------+--------+-------------------------+---------+------
-----------+------------------
 NRM-CGI-011453|BI406491 | Ursus          | arctos         |            |                1 |            | Hona  | 2017 | 8     | 21  | Örnsköldsvik     |        | Västernorrland          |         |      
   63.9055 |          18.1664
 NRM-CGI-011456|BI406568 | Ursus          | arctos         |            |                2 |            | Hona  | 2017 | 8     | 27  | Örnsköldsvik     |        | Västernorrland          |         |      
   63.5202 |          17.3283
```
# Combo-vyer

## select mot combo, få ut rack och tubeid + koordinater

```


CREATE view vw_public4 AS  SELECT t3.specimenid, t3.otherids, t1.genus, t1.species, t1.commonname, t2.identificationid,t3.restricted, t3.sex,t4.year,t4.month,t4.day, t4.city,t4.region,t4.province,t4.country,t4.decimallatitude,t4.decimallongitude
FROM taxonomys t1 
inner join identifications t2 on t1.taxonomyid=t2.taxonomyid 
inner join specimens t3 on t2.specimenid=t3.specimenid 
inner join collectioninfos t4 on t3.collectioninfoid=t4.collectioninfoid;




CREATE view vw_genotypes AS  SELECT  t3.name,t3.tubeid, t1.locus,t1.size, t2.specimenid
from alleles t1 inner join genotypes t2 on t1.genotypeid = t2.genotypeid 
inner join samples t3 on t2.sampleid=t3.sampleid;




CREATE view vw_combination AS  select distinct p.otherids,p.genus,p.species, p.decimallatitude,p.decimallongitude, g.tubeid
from vw_public4 p, vw_genotypes g where p.specimenid=g.specimenid;
```
### select * from vw_combination ; 
```
seqdb_prod=# select  rack.containernumber, comb.tubeid, comb.otherids,comb.genus,comb.species,comb.decimallatitude,comb.decimallongitude 
seqdb_prod-# from vw_combination comb, vw_containernumber rack
seqdb_prod-# where comb.tubeid = rack.tubeid order by rack.containernumber;
 containernumber |   tubeid   |        otherids         | genus | species | decimallatitude | decimallongitude 
-----------------+------------+-------------------------+-------+---------+-----------------+------------------
 3000142572      | 4025802905 | NRM-CGI-009417|BI407297 | Ursus | arctos  |                 |          12.7468
 3000142572      | 4025802855 | NRM-CGI-009866|BI408953 | Ursus | arctos  |                 |          14.7388

```
### new view, collectoninfos -> collectioninfoid
```
CREATE view vw_public200219 AS  SELECT t3.otherids, t1.genus, t1.species, t1.commonname, t2.identificationid,t3.restricted, t3.sex,t4.collectioninfoid,t4.year,t4.month,t4.day, t4.city,t4.region,t4.province,t4.country,t4.decimallatitude,t4.decimallongitude
FROM taxonomys t1 
inner join identifications t2 on t1.taxonomyid=t2.taxonomyid 
inner join specimens t3 on t2.specimenid=t3.specimenid 
inner join collectioninfos t4 on t3.collectioninfoid=t4.collectioninfoid;

```


# Frågor 2020-02-10
Tabeller och views. 

1. [ ] kan man ändra namn exempelvis i vw_public3 från 'city' till 'kommun' ?
2. [ ] kan man spara 'year,month,city' till en 'datum'-kolumn med typen 'date'.
3. [ ] kan man utnyttja den 'spatial funktionalitet' som postgres 9.x ska ha (utan att installera postgis).
4. [ ] möjlighet att använda json-tabell i postgres 9.x ?

## för CGI 
1. [ ] plocka ut platta (rack-id) med felaktiga koordinater. 
2. [ ] Möjlighet att radera hela den plattan
3. [ ] utveckla 'vyn' och hämta ut 'genotypes' alleler
4. [ ] möjligt att köra 'COPY' till json-fil ?

Det är möjligt att kopiera till CSV-fil, är det möjligt att kopiera till json-fil? <p>
 COPY table to CSV-file
```
 COPY (SELECT * from vw_public_2 ) TO '/tmp/vw_public_db.csv' DELIMITER ',' CSV HEADER;
```

### genotypes och alleler.

```
psql -U postgres seqdb_prod
SET search_path TO seqdb;

select t3.name,t3.tubeid, t1.locus,t1.size 
from alleles t1 inner join genotypes t2 on t1.genotypeid = t2.genotypeid 
inner join samples t3 on t2.sampleid=t3.sampleid;

```

