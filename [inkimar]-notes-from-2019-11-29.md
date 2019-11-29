# Excel-files : minimum fields for DNA-Lab

## Pre

**Containers** 
1. container types : ex -> Micronic96/Micronic96 ( 12 columns, 8 rows)
2. Storage containers : container : 30001 (exempel-test)

## Specimen-xls

**Minimum fields**
1. Collection Code (*) - ex : 'NRM-ZOO'
2. (LINK) Specimen Identifier (*) Numeric only - ex '99'
3. (LINK) Sub Id (additional names or codes alternately used to identify the specimen) - ex: '1' eller 'A1-H12'
4. Other IDs (additional names or codes alternately used to identify the specimen) - ( museum id ) ex: 'NRM956269'
5. Genus - ex: 'Bubo'
6. Species -ex: 'bubo'

**Additional fields**
1. Institution Code (column CH) ex : 'NRM' 
2. Permanent Collection Code (column CI) ex : '=$D3' (löpande 'formel', kopiera 'other id')

## Sample-xls (example from DARIOs file)

1. A) Sample Group : DNA-LAB
2. B) Sample Name :  BISE001-07/BISE002-07 etc
3. C) Version :  'auto'
4. D) Extraction Date (YYY/MM/DD) EMPTY
5. AJ) Collection Code Group, ex: DNA-LAB
6. AK) Collection Code , ex: NRM-ZOO
7. AL) Specimen Source , ex 'S* ( S for Specimen, MS for Mixed Specimen)
8. AM) (LINK) Specimen or Mixed Specimen Identifier (ex 100,101)
9. AN) (LINK) SUB ID (matching Specimen Sub Id) (ex: A1,A2)
10. AP) Container Group , ex: DNA-LAB

Scanner-fields
11. AQ) Container Name ex: '30001'
12. AR) Well Row ex: 'A'
13. AS) well Column ex: '1'
14. ?? O) Tube ID ex: '4025804270' (QR-KODEN)

15. Specimen Replicate Version : ex 'A'