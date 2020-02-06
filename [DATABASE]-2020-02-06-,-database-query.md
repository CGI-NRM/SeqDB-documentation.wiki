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
# Creata a view

```
CREATE view vw_public AS SELECT t3.otherids, t1.genus, t1.species, t2.identificationid, t3.sex,t4.city,t4.region,t4.province,t4.country,t4.decimallatitude,t4.decimallongitude
FROM taxonomys t1 
inner join identifications t2 on t1.taxonomyid=t2.taxonomyid 
inner join specimens t3 on t2.specimenid=t3.specimenid 
inner join collectioninfos t4 on t3.collectioninfoid=t4.collectioninfoid;
```

## Select
`select count(*) from vw_public;` 

<p> 
Ska bli 1353 rader
