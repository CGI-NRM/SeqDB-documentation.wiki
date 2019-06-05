# Testing DNA-LAB

## Test import of specimen and sample (column='position')

1. Account, view groups, create groups **'NRM-DNA'** (read+write+delete+create)
2. Specimen collection -> 'Add new specimen collection'-> 'RODESP' (group-name=**'NRM-DNA'**)
3. optional -> add country with abbrevation.
4. Add new container type, (1) container type details = '9x9 papperslåda' ,(2) container type='Starsted 9x9', (3) columns='9', (4) rows='9'
5. Add new Container : (1) Harbour_Seal_2014-01 + (2) Harbour_Seal_2014-02


***

1. import specimen excel -> OK -> 197 records imported.
2. import sample excel -> with 'position'-column  (163 samples) -> NOT OK ( 5juni, mail to aafc)

***
remove all samples:
1. delete from locations;
2. delete from samples;

## Testing CGI