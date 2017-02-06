# Introduction 

I used different official and unofficial docker-images as template and built my own:
    
* [Java JRE-8](https://github.com/docker-library/openjdk/tree/89851f0abc3a83cfad5248102f379d6a0bd3951a/8-jre)
* [Elasticsearch 1.x](https://github.com/docker-library/elasticsearch/tree/master/1.7)
* [LibreCat](https://github.com/LibreCat/LibreCat)
* [MySQL 5.5](https://github.com/docker-library/mysql/tree/f7a67d7634a68d319988ad6f99729bfeaa84ceb2/5.5)

# Installation
In order to install the dockerized LibreCat, you need to install docker-engine and docker-compose on your system. There are comprehensive instruction on the homepage of docker itself:

* [Installing docker](https://docs.docker.com/engine/installation/)
* [Install docker-compse](https://docs.docker.com/compose/install/)

Now you can get everything from the github:

```
$ git clone https://github.com/subugoe/docker_pubdev pubdev
$ cd pubdev
```

In this step you need to decide how to proceed.

##1. [Development (stepwise)](./Development)
##2. Onetime Build
**This approach is deprecated and will be removed in the future!**
Refer to the development page to create a runable version.
Obviously you could still do everything in one single step. In order to do so, you need to build a single `Dockerfile` from the combination of the other two:

```
$ ./full_build.sh
$ docker build --no-cache --tag librecat --force-rm .
```
Alternatively, after creating the `Dockerfile`, you could pass the **LibreCat Core Version** via an argument during the build. This is the case, ONLY if you want to build a different version (not 0.1.0)
```
$ docker build --no-cache --tag librecat --build-arg LIBRECAT_VERSION=0.01_felix --force-rm .
```

_**NOTE**_: If your DBMS is been hosted somewhere else or you use it with different settings, remember to change the data in `conf/local.env` accordingly before you start the bundle.

## Run
In order to make the whole bundle together, you need to run it with `docker-compose`. There are two options to do so:
 1. Build everything:
`$ docker-compose up -d`

 2. Build LibreCat, pull the rest from Internet:
`$ docker-compose -f docker-compose_web.yml up -d`

## Permanent data import
Before you import your data into database and created indexes as well, you need to make sure you not need redo the step every time you restart docker-bundle. For that there are some steps necessary. The steps are describes as follow:

First you make sure to comment in these lines in `docker-compose.yml` file:
```
$ vi docker-compose.yml
--> librecat section
volumes:
  - "/path/to/local/deposit/docker-entrypoint.sh:/srv/LibreCat/docker-entrypoint.sh"
--> mysql section
volumes:
  - "/path/to/local/deposit/mysql:/var/lib/mysql"
--> elasticsearch section
volumes:
  - "/path/to/local/deposit/index:/usr/share/elasticsearch/data"
```
After you are done with import, you need to make sure that your data stays there without being replaced or destroyed. Thus you need to comment out these lines in your `docker-entrypoint.sh`file:
```
$ vi docker-entrypoint.sh
#  mysql -u $MYSQL_USERNAME --password=$MYSQL_ROOT_PASSWORD -h mysqldb < mysql-init.sql
# ./index.sh drop
# ./index.sh create
```

**NOTE** The Steps are already integrated to the `docker-compose` files. Just make sure that the user `librecat:librecat` has enough permissions to write into local Log-folder.

## Not SUB-Goettingen
If you not want to use the `goettingen-layer`, remember to give the location of your own layer:
* **`Dockerfile_Dev`**: git clone https://github.com/subugoe/goefis ${LOCAL_LAYER} ---> change the url to your own repository.

# Error Messages/Warnings
* **_elasticsearch_1  | [\<DATE\> \<TIME\>][INFO ][cluster.routing.allocation.decider] [...] low disk watermark [85%] exceeded on [dK7NVwS1RSazGo4oGy78bA][...] free: xx.xgb[xx.x%], replicas will not be assigned to this node_**

Inside `pubdev_librecat_1` create a script i.e. `cat > curlset` and make it executable with `chomd +x curlset`. Here are the contents of the script:
```
curl -XPUT searchnode:9200/settings -d '{
    "transient" : {
        "cluster.routing.allocation.disk.watermark.low" : "80%",
        "cluster.routing.allocation.disk.watermark.high" : "10gb",
        "cluster.info.update.interval" : "1m"
    }
}'
```
This way you let index to grow at most to 10gb, if it is not enough, change the number to a higher one like 20gb  or more, depends on the freesapce on your disk.

afterwards just run the script with the command:
```
/bin/sh ./curlset
```
If it runs properly, you get back: **`{"acknowledged":true}`**
* **librecat_1       | ERROR 1045 (28000): Access denied for user 'librecat'@'172.19.0.4' (using password: YES)**

There is problem with access rights on the local folders, which is been mounted into container. You need to either change the owner ship of the local log-folder `~/librecat-logs` or simply remove it/comment it out from `docker-compose.yml`. If you decide to change the ownership, you can try with this line (in linux):
```
 $ sudo chown -R 5000 ~/librecat-logs
```