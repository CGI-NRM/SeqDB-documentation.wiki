# Info
Fetch war-file from : https://bitbucket.org/aafc-mbb/seqdb/downloads/ <p>
Deployed using docker ; seqdb and seqdb-portal are on 2 different machines on the NRM-network <p>
here are  the docker-projects 
1. https://github.com/DINA-Web/seqdb-docker
2. https://github.com/Inkimar/seqdb_public-docker

Images are pushed to docker-hub <p>
SSL-cert, relying on the *.nrm.se cert

# Info 3.35 and higher
AAFC release tar-files with the images <p>
to build an image on your machine Run `docker load -i <path-to-image.tar file>`

## Additional information
documentation on the tech-stack <p>

https://bitbucket.org/aafc-mbb/seqdb/src/master/ 


# Releases seqdb.web ('seqdb')
only accessible from inside NRM <p>
images: https://cloud.docker.com/u/dina/repository/docker/dina/seqdb 

| Date  | Version | information  | in production | in test | wip |
| ------------- | ------------- | ------------- | ------------- |------------- | ------------- |
| 2018-03-08  | 3.28.1  | spring-boot*  | 2019-04 (image : v3.28.1b)  | - |
| 2019-05-03  | 3.32-SNAPSHOT**  | switch to Postgres 9.6   | 2019-05-10 ??  | - |
| 2019-06-25  | 3.32  | docker-img =  = IMAGE=dina/seqdb:3.32 | 2019-06-25 | - |
| 2019-09-05  | 3.35  | docker-tar  | YES | YES | - |
| 2019-10-01  | 3.35.3  | docker-tar  | NO | YES | - |
| 2019-11-28 | 3.38.SNAPSHOT  | docker-tar  | NO | NO | 2019-11-29 |

*changes in the Dockerfile

1. New base image : openjdk:8 
2. No need to deploy Tomcat.
3. Use of seqdbconfig.yml for config
4. CMD ["/usr/bin/java", "-jar", "-Dspring.config.additional-location=/root/seqdbconfig.yml","/root/seqdbweb.war"] 

**3.32-SNAPSHOT ( 1-2, message from AAFC about this snapshot)
1. To create specimen using the UI you need to be an admin (regression)
2. Some part of the Public UI (not ready yet) are not working with Postgres. If I remember correctly it’s related to sorting and/or filtering by dates and coordinates.
3. new feature, back to the orignal-template using the 'position'-column


# Releases seqdb.service ('seqdb-portal')
accessible from the outside , https://seqpublic.nrm.se/ <p>
using the seqdb-database : coordinates , use of WGS84 (needs to be transformed) <p>
images: https://cloud.docker.com/u/dina/repository/docker/dina/seqdb_ui 


| Date  | Version | information  | additional |
| ------------- | ------------- | ------------- | ------------- |
| 2019-04-16  | 3.28.1  | -  | - |
| 2019-05-03  | 3.32-SNAPSHOT  | -  | 2019-05-10 ??  |
| 2019-06-25  | 3.32  | docker-img = IMAGE=dina/seqdb_ui:3.32f   | -  |



***
# Tests after each release, these are the basic test 

## Additional tests 
1. are there any new features ?
2. bugs reported and have they been fixed ?
3. performance issues ?
