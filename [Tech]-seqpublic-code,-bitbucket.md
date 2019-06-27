# fetch the artifact from : https://bitbucket.org/aafc-mbb/seqdb/downloads/ 
seqdb.service-3.32-SNAPSHOT.war

# Code
1. public UI is there: https://bitbucket.org/aafc-mbb/seqdb/src/master/seqdb.service/
    - AppMessages.ts : översättningsfil
    - SpecimenExplorerPage.tsx : row=344 'api/specimen'
2. Frontend code: 
    - https://bitbucket.org/aafc-mbb/seqdb/src/master/seqdb.service/src/main/webapp/frontend/src/
3. Code related to entities in the database is there:
   - https://bitbucket.org/aafc-mbb/seqdb/src/master/seqdb.dbi/


## from poff

1. the map component is react-leaflet connecting to OpenStreetMap. 
2. The APIs for Leaflet and OpenStreetMap both use WGS84
3. I’m using react-bootstrap-table which has a feature for exporting the data as csv

# compile

1. mvn --projects seqdb.dbi install
2. mvn --projects seqdb.service install

# notes

1. ts , TypeScript (https://www.typescriptlang.org/docs/home.html)
2.  

