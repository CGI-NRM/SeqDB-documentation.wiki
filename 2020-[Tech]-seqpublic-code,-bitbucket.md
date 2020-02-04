# fetch the artifact from : 

1. https://bitbucket.org/aafc-mbb/seqdb/downloads/ 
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

## From the README -file in aafc-mbb/seqdb/src/master/seqdb.service/ 

seqdb.service

This module provides a standalone web application for viewing specimen data, comprised of a back-end REST API and a front-end search interface.

### Technologies

    1. Spring Boot ( Java application framework ) : https://spring.io/projects/spring-boot/
    2. JSON API ( set of REST web service standards ) : http://jsonapi.org/
    3. Elide ( JSONAPI implementation for Java ) : http://elide.io/
    4. TypeScript ( Typed superset of JavaScript ) : https://www.typescriptlang.org/
    5. React ( JavaScript library for building user interfaces ) : https://reactjs.org/

### System requirements

    1. Java 8
    2. Windows: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
    3. Linux: https://help.ubuntu.com/community/Java
    4. Maven 3
    5. Windows: https://maven.apache.org/download.cgi
    6. Linux: https://maven.apache.org/install.html

### For development:

    1. Node.js ( >=v8.9 ) and NPM ( >=5.5 )
    2. Windows: https://nodejs.org/en/download/
    3. Linux: https://nodejs.org/en/download/package-manager/

### Building

This step requires Maven 3 to be installed. <p> 

    1. cd seqdb/seqdb.service
    2. mvn install
    3. mvn package


The .war file should now be in seqdb.service's target directory.<p>

1. Running for development
   - This step requires Maven 3, Node >=v8.9, and NPM >=5.5 to be installed.
   - After building once, you will want to skip the frontend plugin's execution, because it takes too long to build the front-end app in production mode every time you start the server. To run the server:
   - mvn spring-boot:run -Dfrontend.plugin.skip=true
   - You will be able to access the application at localhost:8080

2. When developing the front-end application you will want to run the front-end in development mode, where the application will quickly reload any time you save a source file. To run in development mode:

    1. cd seqdb/seqdb.service/src/main/webapp/frontend
    2. npm install
    3. npm start

You will only need to run "npm install" whenever you need to fetch the front-end dependencies from npm. "npm start" will run the application and serve it from localhost:3000, but it makes back-end requests to localhost:8080, so you need to make sure that the Spring Boot app is running.
Deployment using Java

    Build the .war file using mvn package.
    Create a yml config file for Spring Boot. You must provide database connection parameters. Example:

# Required database config:
* spring:
   -datasource:
     -url: jdbc:mysql://localhost/seqdbweb_TRUNK?createDatabaseIfNotExist=true&useUnicode=true&characterEncoding=utf-8
     - username: xx
     - password: yy
     - Optional custom port:
       -server.port: 8081

<p>
    Run java -jar seqdb.service-X.XX.war --spring.config.additional-location=./myconfig.yml ( Replace the filenames with your own filenames ) to run the application.



# compile

1. mvn --projects seqdb.dbi install
2. mvn --projects seqdb.service install

# notes

1. ts , TypeScript (https://www.typescriptlang.org/docs/home.html)
2.  

