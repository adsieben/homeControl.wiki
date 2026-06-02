# Installation with [Docker](https://mariadb.com/docs/server/server-management/automated-mariadb-deployment-and-administration/docker-and-mariadb/installing-and-using-mariadb-via-docker)

https://hub.docker.com/_/mariadb

Search a suitable mariadb image
```
docker search mariadb
```
```
docker pull mariadb.latest
```

## Start the server
```
docker run --restart always --detach --name some-mariadb --env MARIADB_ALLOW_EMPTY_ROOT_PASSWORD=1 --port 3306:3306 mariadb:latest
docker run --restart always --detach --name mariadbtest  --env MYSQL_ROOT_PASSWORD=mypass --port 3306:3306 mariadb:lts
docker run --restart always -d -n mariadbtest -e MYSQL_ROOT_PASSWORD=mypass -p 3306:3306 mariadb:lts
```

A directory outside the container can be specified to store data:
```
docker run --name some-mariadb -v /my/own/datadir:/var/lib/mysql:Z -e MARIADB_ROOT_PASSWORD=my-secret-pw -d mariadb:latest
```
The -v /my/own/datadir:/var/lib/mysql:Z part of the command mounts the /my/own/datadir directory from the underlying host system as /var/lib/mysql inside the container, where MariaDB by default will write its data files.

## Open an admin console
An admin console can be run in docker with the same image, but it is in another container, that will 
be removed when exited.

```
docker run -it --rm mariadb:lts mariadb -h host -u example-user -p --database db1
```





docker exec -it some-mariadb bash

docker logs some-mariadb
docker stop --time=30 mariadbtest
docker kill mariadbtest

In case we want to destroy a container, perhaps because the image does not suit our needs, we can stop it and then run:

docker rm mariadbtest
Note that the command above does not destroy the data volume that Docker has created for /var/lib/mysql. If you want to destroy the volume as well, use:

docker rm -v mariadbtest

# DB-Administration
## Data
### [Create Database](https://mariadb.com/docs/server/reference/sql-statements/data-definition/create/create-database)
```
CREATE DATABASE energyControl;
```
## User 
### [Create User](https://mariadb.com/docs/server/reference/sql-statements/account-management-sql-statements/create-user)
```
CREATE USER 'smart' IDENTIFIED BY 'smart' PASSWORD EXPIRE NEVER;
CREATE USER 'smartReader' IDENTIFIED BY 'smartReader' PASSWORD EXPIRE NEVER;
GRANT ALL PRIVILEGES ON energyControl.* TO 'smart'@'%';
GRANT SELECT ON energyControl.* TO 'smartReader'@'%';
```
