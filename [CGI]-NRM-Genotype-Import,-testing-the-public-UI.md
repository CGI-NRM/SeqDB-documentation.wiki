# SEQDB: NRM-Genotype step-by-step 
Tested on the DO-Testmachine 

1. [ ] import first rack, check public-ui
2. [ ] import second rack, check public-ui (paging) 

## SEQDB version 3.37-SNAPSHOT (2020-03-02)

- seqdb-beta.dina-web.net (Digital Ocean machine)
- OBS: No predefined 'Storage Container Types' - you will have to create the 1st one (12colx8row)


## Presumption
* You have scanned a rack with 96 viles, every rack has a unique rack-id
* The scanner will produce a csv-file, see example [csv-file](https://github.com/CGI-NRM/SeqDB-documentation/blob/master/micronic-scanner/NRM-DNA2_0001_3000142732_20180608.csv)
* Workflow: Merge the csv-file with sample-data [Allele](https://en.wikipedia.org/wiki/Allele) AND with  meta-data from [rovbase](http://www.rovbase.se/)


## Before importing the Excel-sheet to SeqDB
* You need to create a Group : Here '**NRM-CGI**' (with {read,write,delete,create})
* You need to have the rack-id of your rack : Here '3000142931'
* Verify:  that the Genus species does not contain Swedish character such as;  'Ä' / 'Å' or 'Ö'  

1. Log into the SeqDB application
2. Landing Page → 'Storage'/'Storage Container Types'
   * 2.1 'Add New Container Type ' → select group ('**NRM-CGI**') , 'Type Name'&'Type ' + 'Columns'&'Rows'(12&8)
   * 2.2 resulting plate Rows=A-H, Columns=1-12
3. Landing Page → Storage/ 'Storage Containers '
   * 3.1 ‘Add New Container’ (96wells) 
   * 3.2 ‘Select Options’  → select the appropriate group : Here 'NRM-CGI'
   * 3.3 'Container Name' = ‘rack-id ’ (should be the same as the micronic-id , i.e. '3000142931') - Row
   * 3.4 'Select a Container Type  , see the previous step - use one of the containers that you have created.
   * 3.5  NOT NOW: if appropriate choose a 'Storage Unit'  

## Import the Excel Sheet
1. Landing Page → choose: Import / ’Spreadsheet Import Page’
2. 'Select importer' → drop down, choose → ‘NRM Genotype’  (do not check checkbox)
3. 'Select Group' -> 'NRM-CGI'
4. 'Choose file'  → choose the excel-sheet that you want to import → press the submit-button
5. The excel-sheet contains 96 records
6. **If the import is successful** → You should get the feedback `96 records imported successfully`

# SEQPUBLIC version 3.35 (2020-03-02) 

Check if all is ok after import 

0. Clean slate, empty the test-database, stage for CGI
1. Testing is done on the test-machine (Digital Ocean) Only CGI import.
2. IMAGE = seqdb-public-ui:3.35 (tar-file from AAFC)


## of '3000142931'  

[file 3000142931](https://github.com/CGI-NRM/SeqDB-documentation/blob/master/workflow-cgi/version-3.35/4.done/Plate_3000142931wb.xlsx)

* add the rack to seqdb (https://seqdb-beta.dina-web.net/login.jsp)
* Imports works
* now 96 records in the db


*  check the public UI
*  https://seqpublic-beta.dina-web.net/

1. search 'arctos'
2. works (observer, no paging is available because there are only 96 viles.)

## of '3000142742' 

[file 3000142742](https://github.com/CGI-NRM/SeqDB-documentation/blob/master/workflow-cgi/version-3.35/4.done/Plate_3000142742.xlsx)

* add the rack to seqdb (https://seqdb-beta.dina-web.net/login.jsp)
* Imports works
* now **192** records in the db

*  https://seqpublic-beta.dina-web.net/

1. search 'arctos'
2. first page (1 to 100) ; 
3. press '2', page -> 2 -> `Error: request failed with status code 500`
