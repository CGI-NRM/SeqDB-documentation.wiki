# NRM-Genotype step-by-step 

## version 3.37 , 2020-03-02

https://seqdb.nrm.se 
- Only accessible from within NRM-firewall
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
2. ‘Select importer ’ → drop down, choose → ‘NRM Genotype ’  (do not check checkbox)
3. ‘Container  Type ’  → drop down, choose →’96 Well 12*8 plate ’
4. ‘Choose file’  → choose the excel-sheet that you want to import → press the submit-button
5. The excel-sheet contains 96 records
6. If the import is successful → You should get the feedback the import was without errors

### note on version 3.32 -> need to create the 'Container type' 

* Number of Column :12 
* Number of Rows : 8 

Q: Collection code = NRM-CGI ? needed or not ?

## Verify the Import
Do the following 3 checks ; Collections, Genotypes and Storage

**Collections**
1. Log into the SeqDB application
2. Landing Page → Collections / ’Specimens’
3.  ‘Specimen Records’ → displays ‘102 specimens found’ (If this is your very first batch 96+6exampels = 102)

**Genotypes**
1. Landing Page → Genotyping / ’Genotypes’
2. You should see your 96 Genotypes in the table

**Storage**
1. Landing Page → Storage / ’Storage Containers’
2. Click in the table on the record that is your 'Container Name'
3. New page opens : you should see a matrix ([A-H] - [1-12])
4. The id for each cell/vial is your persistent ID (NRM-CGI-<nr>A)
5. Click on a random cell/vial 
6. New page opens : 'Sample Details'
7. Check if all your details are present.




