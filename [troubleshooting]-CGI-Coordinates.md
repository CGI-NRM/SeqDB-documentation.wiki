Vi kontrollerar detta Lokalt:

# Publikt
https://seqpublic-lab.nrm.se/?filter[species]=arctos


Bläddrar till sidan 2 :-> Error-500
-> https://seqpublic-lab.nrm.se/?filter[species]=arctos&page[number]=2

# Plattor som saknar

## platta som saknar en decimallatitude:
3000142572

## platta som saknar både decimallatitude och decimallongitude
3000142650


# TODO

## lokalt först.
1. uppdatera decimallatitude på platta '3000142572' , måste ha tag i collectioninfoid


# Lokalt med dbvis, vyer finns bara lokalt än så länge
måste göra update på koordinater:
select  rack.containernumber, comb.tubeid, comb.otherids,comb.genus,comb.species,comb.decimallatitude,comb.decimallongitude 
from vw_combination comb, vw_containernumber rack
where comb.tubeid = rack.tubeid order by rack.containernumber;



