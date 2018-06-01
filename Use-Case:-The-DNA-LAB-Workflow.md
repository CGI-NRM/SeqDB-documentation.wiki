# How to import the excel-sheets (2 sheets)
1. 'sample'-file
2. 'specimen'-file

## Presumption
* You have scanned a rack with 96 viles, every rack has a unique rack-id
* The scanner will produce a csv-file

## Before importing the Excel-sheets to SeqDB
* You need to have the rack-id of your rack (scanner)

1. If you do not have a 'group' in SeqDB, then create a new group
   - this group should reference the group in the sample- and specimen-file 
2. If you do not have the 'Specimen Collection' present, then create the 'Specimen Collection'
   - this 'Specimen Collection' should reference the 'Specimen Collection' in the sample- and specimen-file  

