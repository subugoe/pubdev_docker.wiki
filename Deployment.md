Introduction
============

At the beginning there was only one Dockerfile, but since nobody really wanted
to have a real local installation of LibreCat and it’s dependencies the
Dockerfile was reworked to assist in development. This turned out to be quite
slow, each build can run for about 30 minutes. So the next step was to have an
Dockerfile for a base system which is the underlaying operating system and
LibreCat and its Perl dependencies. This is what `Dockerfile_Base` is currently.
On top of that is `Dockerfile_Dev` which contains the steps relevant for local
adoption and the necessary tools, like debugger support, and if needed again in
the future a NodeJS based tool chain for CSS processing listing and so on.

Currently there is one step missing, the part wich does create a image for
production. It will have some other, sometimes even contradicting requirements,
for example which ports should be open, reduce the foot print of the image where
possible or if there should be deployment related processes (backups, data
transformations). This would be `Dockerfile_Prod`.

this seperation of concerns might also apply to the `docker-compose.yml` file,
there already is a `docker-compose_dev.yml`.

Overview
========

![Overview](https://cdn.rawgit.com/wiki/subugoe/pubdev_docker/images/GRO-deployment-and-development.svg)

Requirements
============

Development image
-----------------

-   Perl debugger

-   NodeJS toolchain support

-   Open ports of all services for easier function test

-   Size doesn’t matter, but build time does, even `rm` takes time

-   Inclusion of test data

-   Initial setup from provided test data

-   Data handling (aka Docker Volumes) shouldn’t be needed

Production image
----------------

-   Reduced size, whats not really needed shouldn’t be in there

-   As few as possible ports should be open to the outside

-   Test data should be in the image

-   development related tools shouldn’t be in place

-   There might be the requirement to have a possibility to integrate data
    transformations (for example is an update requires a change to the schema)

-   Integrity checks for configuration / data.

Current status
==============

The `Dockerfile_Base` has been reworked to remove most (only NodeJS is left)
development related changes. `Dockerfile_Dev` now contains the installation of
the Perl debugger. `Dockerfile_Prod` is in place along with a specific entry
point (`docker-entrypoint_Prod.sh`) and `docker-compose_Prod.yml`. These are
also running on the server.

Next steps
==========

-   Integrate the changes need to do the LDAP authentication

-   Create a workflow which also handles the data migration for the staging
    sever

Updating 
=========

The Updating on the server is done with the following commands. Make sure, that
a `git pull` doesn’t overwrite deployment related settings, like configuration
of connections to external services (like LDAP and MySQL):

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
 git pull -s ours
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Keep in mind that you should use the deployment oriented commands on the server:

First build the base image.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
docker build --tag librecat_base --no-cache --force-rm -f Dockerfile_Base .
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Then the production image.
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
docker build --tag librecat --no-cache --force-rm -f Dockerfile_Prod .  
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
docker-compose -f docker-compose_Prod.yml down
docker-compose -f docker-compose_Prod.yml up -d      
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Then you can enter the running system and add the data needed.

Data Handling and configuration
===============================
Since this topic relate to Göttingen specific things, like database settings and personal data, this is in the [GWDG GitLab](https://gitlab.gwdg.de/sub-gro/data/wikis/data-import-to-production-system).