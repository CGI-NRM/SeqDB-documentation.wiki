# Test the workflow in seqdb-
https://seqdb-beta.dina-web.net/login.jsp

Prova att ladda in i seqdb-beta:

1. Mappa kolumnerna mot kolumner i någon template

Specimen
1.a OK-specimen : NRM-CGI2 					- i kolumn = 'Group Name'
1.b OK-Specimen : 4.1-595-2018 				- i kolumn = 'Projects'
1.c OK-Specimen : NRM-CGI-ANNAT     			- i kolumn = 'Collection Code'
1.d OK-Specimen : NRM-CGI-909090 (såkallat NRM persistent) 	- i kolumn = 'Others id' 
1.e OK-Specimen : Unio Crassus ( Prov-typ (el. sample-type) - i kolumn 'synonym'
1.f OK-Specimen : M1-MXX (sample-source)                    - i kolumn 

kolumn som finns i specimen = 'Tissue type' och 'Extra info' 
Sample-source	
sample-name	


Position	
Tube-ID	
Container-ID	
NRM-ID	
Freezer-room	
Freezer-box	
Freezer-postition


2.
prova: specimen och sample ....
-> The files should be imported in that order; 
(1) specimen-file

(2) sample-file.


3. Logga in på Seqdb -workflow
3.1 fyll i SeqDB
Skapa GROUP = NRM-CGI2 (1.a) -> DONE
Skapa collection code = NRM-CGI-ANNAT (1.c) -> DONE
Skapa project  = 4.1-595-2018  (1.b) -> DONE
3.2
Försök importera filen 'Specimen-test_a.xlsx'  -> https://seqdb-beta.dina-web.net/linkImporter.html 
klagar på -> Row #3: For input string: "M2" 
ändrar specimen-identifier till int '22'
fungerar nu -> 
får in 
-> group-name = nrm_CGI2, Colelction Code = NRM-CGI-ANNAT, Specimen Identifier = 22, sub id = 2 (löpnummer är det tänkt), Other ids = NRM-CGI-909090 (såsom persistent nummer).
får inte in 
-> Projects ???? 


