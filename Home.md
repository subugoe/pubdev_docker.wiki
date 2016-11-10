# Introduction 

I used different official and unofficial docker-images as template and built my own:
    
* [Java JRE-8](https://github.com/docker-library/openjdk/tree/89851f0abc3a83cfad5248102f379d6a0bd3951a/8-jre)
* [MongoDB](https://github.com/docker-library/mongo/tree/4bb17b336a05ad85c9bf83b103d21529e27e62f9/3.2)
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

##  Development (stepwise)
In order to make the development faster, we decided to break-apart the Dockerfiles. With this, before you use docker-compose to start the bundle, you need to first create a Base-Image of it:

_**NOTE**_: If you create the Base image under another name, you should just change the From-line in Dockerfile to the proper Image-Name.
```
$ docker build --tag librecat_base --no-cache --force-rm -f Dockerfile_Base .
$ docker build --tag librecat --no-cache --force-rm -f Dockerfile_Dev .
$ docker-compose up -d
```
Now, if there would be any changes, you just need to rebuild the last images:

`$ docker build --no-cache --tag librecat --force-rm -f Dockerfile_Dev .`

Remember to kill everything if you are done with:

`$ docker-compose down`

### Setup the workflow

  To speed up the build of a development container, which only contains Goettingen specific changes, there are now two Docker images, a base image and a dev image.
  **You need to keep in mind, that you need to rebuild both images if you want to pull in changes made to the master branch of LibreCat.**
  the first two steps is a above, compile and create the images.

  Afterwards you might start the bundle without any debugger support.

    $ docker-compose up

### Using a debugger

  You can also attach a IDE with Perl debugger, currently the [Camelcade Debugger](https://github.com/Camelcade) is supported, we recommend [IntelliJ IDEA](https://www.jetbrains.com/idea/)
  
  First you need to set up the source files, to do the you just need to run a script which pulls together the sources and Perl modules from GitHub and CPAN in a structure similar to the one inside the container. You just need to run, make sure you have `cpanm` on path:

    $ ./setup-dev.sh

  **Keep in mind that you need to rerun this script if you build a need base image with a newer checkout of the Librecat master branch.** After this you need to follow the instruchtions for setting up a new project in the [Camelcade Wiki](https://github.com/Camelcade/Perl5-IDEA/wiki/Getting-started:-IntelliJ-IDEA). Use this directory as the root for the new project and create a module with the contents of the `src` subdirectory populated by the script.

  The next step is to set up a debug configuration as in the screenshot.

![Camelcade configuration](https://github.com/subugoe/pubdev_docker/tree/master/docs/img/Camelcade.png?raw=true)

  Make sure, that 'Single Instance only' is set, enabling non-interactive debugging allows you to suspend the execution at any point, if you take the Docker bundle as provided, the remote project root is `/srv/LibreCat/`, the remote process will wait for the debugger to attach, the host will be 'localhost' and the port is '5005'.  

  Then start the bundle with a modified call of `docker-compose`:

    $ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up 

  After that wait until you see a line that the debugger is waiting for connections and launch the debug configuration from IntelliJ IDEA (screenshot above). You should see the position where the execution of the scripts starts.
  
  The first debugger connection used to stop inside `carton`, but now we are getting directly into `Plack`.

## TODO list

  * Currently the debugger seems to be stuck in the frameworks, even we are now capable to get directly into `Plack`.

## Onetime Run
Obviously you could still do everything in one single step:

`$ docker build --no-cache --tag pubdev_librecat --force-rm -f Dockerfile_Full .`

_**NOTE**_: Remember to change the **MYSQL_PASSWORD** and/or **MYSQL_ROOT_PASSWORD** to something else before you put the bundle online.

## Permanent data import
Before you import your data into database and created indexes as well, you need to make sure you not need redo the step every time you restart docker-bundle. For that there are some steps neccassary. First you make sure to comment in these lines in `docker-compose.yml` file:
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

**NOTE** The better solution would be to use data-containers for storage which will be available soon.

## Not SUB Goettinge
If you not want to use the `goettingen-layer`, you should process as follow:
* remove the git-clone:
* download all 3-files from `goefis/config` and map them accordingly in `docker-compose.yml` and correct the `docker-entrypoint.sh` file.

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
