https://miso-lims.github.io/miso-lims/latest/adm/compose-installation-guide.html

1. export MISO_DB_USER=tgaclims && export MISO_DB=lims && export MISO_DB_PASSWORD_FILE=./.miso_db_password && export MISO_TAG=latest 
2. docker-compose -f demo.plain.yml up
3. ERROR: no such image: misolims/miso-lims-migration:: invalid reference format
4. docker-compose ps
5. fails at first attempt, running (2) again and then it works.
6. For both environments, navigate to http://localhost/miso and use the credentials admin/admin.

batch-uploading ??


