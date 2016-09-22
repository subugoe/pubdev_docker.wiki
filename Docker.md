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