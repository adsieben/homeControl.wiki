# Installation with Docker
https://mariadb.com/docs/server/server-management/automated-mariadb-deployment-and-administration/docker-and-mariadb/installing-and-using-mariadb-via-docker

https://hub.docker.com/_/mariadb

Search a suitable mariadb image
```
docker search mariadb
```
```
docker pull mariadb.latest
```

docker run --restart always --detach --name some-mariadb --env MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1 --port 3306:3306 mariadb:latest
docker run --restart always --detach --name mariadbtest  --env MYSQL_ROOT_PASSWORD=mypass --port 3306:3306 mariadb:lts
docker run -d -n mariadbtest -e MYSQL_ROOT_PASSWORD=mypass -p 3306:3306 mariadb:lts

The following command starts another mariadb container instance and runs the mariadb command line client against your original mariadb container, allowing you to execute SQL statements against your database instance:

$ docker run -it --network some-network --rm mariadb mariadb -h some-mariadb -u example-user
... where some-mariadb is the name of your original mariadb container (connected to the some-network Docker network).

This image can also be used as a client for non-Docker or remote instances:

$ docker run -it --rm mariadb mariadb --host <server container IP> --user example-user --password --database test

$ docker run --name some-mariadb -v /my/own/datadir:/var/lib/mysql:Z -e MARIADB_ROOT_PASSWORD=my-secret-pw -d mariadb:latest
The -v /my/own/datadir:/var/lib/mysql:Z part of the command mounts the /my/own/datadir directory from the underlying host system as /var/lib/mysql inside the container, where MariaDB by default will write its data files.



docker exec -it some-mariadb bash

docker logs some-mariadb
docker stop --time=30 mariadbtest
docker kill mariadbtest

In case we want to destroy a container, perhaps because the image does not suit our needs, we can stop it and then run:

docker rm mariadbtest
Note that the command above does not destroy the data volume that Docker has created for /var/lib/mysql. If you want to destroy the volume as well, use:

docker rm -v mariadbtest
