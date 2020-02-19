# dbvis

# SQL Query  rack.containernumber

select  rack.containernumber, comb.tubeid, comb.otherids, comb.genus,comb.species, comb.decimallatitude, comb.decimallongitude 
from vw_combination comb, vw_containernumber rack
where comb.tubeid = rack.tubeid order by rack.containernumber;

