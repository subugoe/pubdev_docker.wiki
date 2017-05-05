In order to make the development faster, we decided to break-apart the
Dockerfiles. With this, before you use docker-compose to start the bundle, you
need to first create a Base-Image of it:

*NOTE*: If you create the Base image under another name, you should just change
the From-line in Dockerfile to the proper Image-Name.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
$ docker build --tag librecat_base --no-cache --force-rm -f Dockerfile_Base .
$ docker build --tag librecat --no-cache --force-rm -f Dockerfile_Dev .
$ docker-compose up -d
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

(One can speed up the process by omitting the `--no-cache` argument.)

Now, if there would be any changes, you just need to rebuild the last images:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
$ docker build --no-cache --tag librecat --force-rm -f Dockerfile_Dev .
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Alternatively, you could pass the **LibreCat Core Version** via an argument
during the build. This is the case, ONLY if you want to build a different
version (now 0.6.1 for master and 0.6.1 for dev)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
$ docker build --no-cache --tag librecat_base --build-arg LIBRECAT_VERSION=0.5.2 --force-rm -f Dockerfile_Base .
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

It is also possible to pass the **LibreCat repository location**, this might be
useful to use your own cloned repository to these something that you plan to get
merged as pull request.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
$ docker build --no-cache --tag librecat_base --build-arg LIBRECAT_LOCATION=https://github.com/LibreCat/LibreCat.git --force-rm -f Dockerfile_Base .
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Remember to kill everything if you are done with:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
$ docker-compose down
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Setup the workflow

To speed up the build of a development container, which only contains Goettingen
specific changes, there are now two Docker images, a base image and a dev image.
**You need to keep in mind, that you need to rebuild both images if you want to
pull in changes made to the master branch of LibreCat.** the first two steps is
a above, compile and create the images.

Afterwards you might start the bundle without any debugger support.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ docker-compose up
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Using a debugger

You can also attach a IDE with Perl debugger, currently the [Camelcade
Debugger](https://github.com/Camelcade) is supported, we recommend [IntelliJ
IDEA](https://www.jetbrains.com/idea/)

First you need to set up the source files, to do the you just need to run a
script which pulls together the sources and Perl modules from GitHub and CPAN in
a structure similar to the one inside the container. You just need to run, make
sure you have `cpanm` on path:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ ./setup-dev.sh
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Keep in mind that you need to rerun this script if you build a need base image
with a newer checkout of the Librecat master branch.** After this you need to
follow the instruchtions for setting up a new project in the [Camelcade
Wiki](https://github.com/Camelcade/Perl5-IDEA/wiki/Getting-started:-IntelliJ-IDEA).
Use this directory as the root for the new project and create a module with the
contents of the `src` subdirectory populated by the script.

The next step is to set up a debug configuration as in the screenshot.

![Camelcade configuration](./images/Camelcade.png)

Make sure, that 'Single Instance only' is set, enabling non-interactive
debugging allows you to suspend the execution at any point, if you take the
Docker bundle as provided, the remote project root is `/srv/LibreCat/`, the
remote process will wait for the debugger to attach, the host will be
'localhost' and the port is '5005'.

Then start the bundle with a modified call of `docker-compose`:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
`$ docker-compose -f docker-compose.yml -f docker-compose_dev.yml up`
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After that wait until you see a line that the debugger is waiting for
connections and launch the debug configuration from IntelliJ IDEA (screenshot
above). You should see the position where the execution of the scripts starts.

The first debugger connection used to stop inside `carton`, but now we are
getting directly into `Plack`.

Patch-workflow for keeping the layer thin
-----------------------------------------

The current `dev` branch contains a script called `robonils.sh`(might be renamed
if the approach will be used), which can apply patches to LibreCat during the
build of `Dockerfile_Dev`. The intended Workglow as follows: \#\#\# Basic
Workflow \* 1) Checkout the current Master of LibreCat

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ git clone https://github.com/LibreCat/LibreCat.git
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-   Create a local branch, it wouldn't not used to commit changes, but to have a
    reference point for a set of chances related to one issue. It is recommended
    to name the branch related to the issue it should be fixed. To create and
    checkout a branch the following can be used (the `cd LibreCat` is implied):

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ git checkout -b issue-1
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-   Do your changes and commit them. (No example provided)

-   After you solved the issue create a patch file which contains the
    differences against the master branch:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ git format-patch master --stdout > patches/issue-1.patch
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You can now remove the branch.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ git checkout master
    $ git branch -D issue-1 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-   Add the resulting patch to the patches directory of
    [this](https://github.com/subugoe/pubdev_docker) project.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ git add patches/issue-1.patch
    $ git commit patches/issue-1.patch -m "Finally! I've did solved ugly #1"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-   Rebuild the `Dockerfile_Dev`

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ docker build --tag librecat --no-cache --force-rm -f Dockerfile_Dev .
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Workflow for new versions of LibreCat

-   Either update the `Dockerfile_Base`and increase the version number for
    LibreCat and rebuild:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ docker build --tag librecat_base --no-cache --force-rm -f Dockerfile_Base .
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Or specify a version to be used on the command line:

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ docker build --no-cache --tag librecat_base --build-arg LIBRECAT_VERSION=0.01_felix --force-rm -f Dockerfile_Base .
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-   Rebuild the `Dockerfile_Dev`

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    $ docker build --tag librecat --no-cache --force-rm -f Dockerfile_Dev .
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-   Check if the build ran completely. If your patches are conflicting with
    changes made to the core the build will just fail. `robonils.sh`currently
    doesn't even tries to find fuzzy replacements.

-   If a patch fails rework it based on a current version and re-add it using
    the workflow above.

### Technical background

During the build of `Dockerfile_Dev` the Dockerfile copies everything in
`patches`to the root directory of it's LibreCat installation and starts the
script `robonils.sh`. This applies all patches, **all changed files are copied
into our local layer directory** and the original state will be restored via
`git reset --hard`. This way, there is always a clean core and thin layer which
is partly constructed during the build time. The script will try to apply the
patches in the order given by the file system, which is on Ubuntu with GNU ls a
sorted order. This way one could make sure that the patches are applied in an
intended order by prefixing their names with a number with leading zeros.

The Script als distinguishes between `*.patch` files which will be applied by
using `patch` and `*.diff` files which will be applied using `git apply`.
`*.diff` files are applied with some fuzziness, so changes in white space,
should not that easily break a patch.

### Notes

-   The patches will be applied every time when you build the Dockerfile_Dev.

-   You can make sure in which order they will be applied by prefixing their
    names with a number with leading zeros.

    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     0001head.patch
     0002fix-links.patch
     0003remove-ie-notice.diff
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-   They can either have an file name ending like `*.patch` (to be applied with
    the `patch` command) or `*.diff` to be applied with `git apply`, the later
    to be used to add binary data.

-   You can use `setup-dev.sh` to create a development tree with the patches
    included. Note, that `setup-dev.sh` will clean your tree (**read: remove all
    your changes**) before applying patches. Use with caution! You can also
    specify a directory where the sources should be located. If none is
    specified it will use `./src` for the LibreCat things. Example how to call
    the script and create a source directory on the same level as the
    `pubdev_docker` directory:

    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    bash setup-dev.sh ../librecat
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

### Patch workflow to use fixes from the dev branch

The patch workflow can also operate on the Perl libraries. One can download
every commit from GitHub by appending `.patch` to an URL after the commit id.
There is currently the convention to prefix such patches with 9 and use the
actual version number of LibreCat for as the next three digits. A patch agains
version 0.3.2 will be numbered 9032. This format is required to let
`robonils.sh` know whether a patch depends on a version or should be applied
always. These type of patches should work only for one version. The number might
collide, but that isn’t a problem yet.

-   Change to the `patches` directory.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
cd patches
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-   Download the patch with a name created by the schema above

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
wget -O 9032fix-citations.diff https://github.com/LibreCat/LibreCat/commit/a873e3be0c32d1072156deff47572ab44df7d64f.patch
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 

TODO list
---------

-   Currently the debugger seems to be stuck in the frameworks, even we are now
    capable to get directly into `Plack`.
