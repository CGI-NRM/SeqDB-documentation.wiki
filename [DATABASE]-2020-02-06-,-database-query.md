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