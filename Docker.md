# Using docker command line
You can take a look at original [docker command line references](https://docs.docker.com/engine/reference/commandline/cli/)

Here are some simple hints:
* To access the environment inside docker you use `docker exec` command, like:

```
$ docker exec --tty --interactive --user root pubdev_librecat_1 bash
```

* You can always copy files into container from host system and vice versa:

```
$ docker cp myfile.txt pubdev_libreact_1:/srv/LibreCat/
```
## [--tag](https://docs.docker.com/engine/reference/commandline/build/#tag-image--t)
Please consider too always use this option according to your build. In this project, the second images is been built based on the first one, and `docker-compose` uses the second one. So if you don't want to make a lot of changes in too many files, just make sure you use the tags specified in this wiki.

## [--force-rm](https://docs.docker.com/engine/reference/commandline/build/)
During the build for every line in a _Dockerfile_, docker creats a temporary container. This option, though it is set per default, makes sure, that these containers are all removed after each layer is successfully been built.

## [--no-cache](https://docs.docker.com/engine/reference/commandline/build/)
If you are testing building an Image, or you want to build it only once, you may want to use this option. With this option you make sure to build every single layer anew. But if you just made a simple change in one part of your _Dockerfile_ and you want to rebuild it, you could remove this option and reuse the already created layers and therefor save time by not rebuilding them again.

# docker-compose
You can take a look at original [compose file references](https://docs.docker.com/compose/compose-file/)

Here you may have some tips:
* To map folders or files from the host system into the container via volumes. What you need is to comment in some lines in `docker-compose.yml` file and make changes according you personal system's settings:
```
$ vi docker-compose.yml
volumes:
  - "/path/to/local/deposit/catmandu.store.yml:/srv/LibreCat/catmandu.store.yml"
  - "/path/to/local/deposit/views:/srv/LibreCat/views"
```
* If you want to see if the compose-command is running smoothly, you may want to try it once without detaching it:

```
$ docker-compose up
```

If it runs correctly, you just use **CTRL+C** to break it process. Just remember to clean-up the containers:

```
$ docker-compose down
```

Now you can start it again detached:

```
$ docker-compose up --detach
```