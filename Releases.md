# Info
Fetch war-file from : https://bitbucket.org/aafc-mbb/seqdb/downloads/ <p>
Deployed using docker ; seqdb and seqdb-portal are on 2 different machines on the NRM-network <p>
here is the docker-project ; https://github.com/DINA-Web/seqdb-docker <p>
Images are pushed to docker-hub <p>
SSL-cert, relying on the *.nrm.se cert

## Additional information
documentation on the tech-stack <p>

https://bitbucket.org/aafc-mbb/seqdb/src/master/ 


# Releases seqdb.web ('seqdb')
only accessible from inside NRM <p>
images: https://cloud.docker.com/u/dina/repository/docker/dina/seqdb 

| Date  | Version | information  | in production |
| ------------- | ------------- | ------------- | ------------- |
| 2019-05-03  | 3.32-SNAPSHOT  | switch to Postgres 9.6   | 2019-05-10 ??  |
| - | -  | -  | -  |

# Releases seqdb.service ('seqdb-portal')
accessible from the outside , https://seqpublic.nrm.se/ <p>
using the seqdb-database : coordinates , use of WGS84 (needs to be transformed) <p>
images: https://cloud.docker.com/u/dina/repository/docker/dina/seqdb_ui 


| Date  | Version | information  | additional |
| ------------- | ------------- | ------------- | ------------- |
| 2019-04-16  | 3.28.1  | -  | - |
| 2019-05-03  | 3.32-SNAPSHOT  | -  | 2019-05-10 ??  |