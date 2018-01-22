
## pkgcache - a simple "plug in" for Docker build ##

In this exercise, you will create a simple _package server_ to provide an easy method for injecting non-repository packages into a Docker build process utilizing an **NGINX** server container.  

----

#### Goals ####

The goals of this exercise are to become familiar with the Docker _network_ and _volume_ commands, as well as to realize the versatility of _network bridges_.  

Refer to the following Docker documents:  

- [Work with network commands](https://docs.docker.com/engine/userguide/networking/work-with-networks/)  
- [Manage data in Docker](https://docs.docker.com/engine/admin/volumes/)  
- [Use volumes](https://docs.docker.com/engine/admin/volumes/volumes/)  

And to the following Docker Hub image descriptions:  

- [NGINX](https://hub.docker.com/_/nginx/)  
- [earthwalksoftware/alpine-nginx](https://hub.docker.com/r/earthwalksoftware/alpine-nginx/)  
- [nimmis/alpine-micro](https://hub.docker.com/r/nimmis/alpine-micro/)  

Additional reading:  

- [Understanding Volumes in Docker](http://container-solutions.com/understanding-volumes-docker/)  

----

### Brief overview ###
Sometimes externally available files (e.g. tar, tgz, zip) are required to complete a Docker build process.  The task is to create a method, using only existing Docker containers and Docker resources, to add files to a file-cache and retrieve files from the file-cache by the running Docker build process.  

The following components will be used:  

- **pkgcache**  
A Docker _volume_ for storing (caching) and retrieving the files.  This is the file-cache.  

- **pkgnet**  
A Docker _network bridge_ for communications between the various components.  

- **pkgnginx**  
This is an un-modified _NGINX_ server image in a container providing download (read-only) access to the _pkgcache_ files.  No index is produced, and packages (files) are accessed by their full package name using **http**.  

- **pkgcli**  
The _nimmis/alpine-micro_ image is used as a _pkgcache client_, providing read/write access to the _pkgcache_ and Linux commands to download from external (LAN/WAN) sources to the _pkgcache_.

This exercise consists of the following steps:
1. Create the **pkgnet** network bridge;
2. Create the **pkgcache** Docker volume;
3. Download the _earthwalksoftware/alpine-nginx_ and _nimmis/alpine-micro:3.6_ Docker images;
4. Create the **pkgnginx** container;
5. Create the **pkgcli** container from _alpine-micro:3.6_;
6. Run tests;
7. A real-life example.

----

## Creating the pkgcache docker environment ##  

#### Create a user-defined network bridge.
(modified 2018-01-22).

Enter the following command on the docker host console:  

    docker network create -d bridge --subnet=172.32.0.0/16 pkgnet  

This will create a new _user-defined bridge_ network on subnet **172.32.0.0** named _pkgnet_.  Choose an unused network ip address for the _subnet_, or the host won’t allow the network to be created (no overlaps of IP addressing with other subnets).  

If access to other networks from this subnet is to be isoloated, use the _internal_ flag:  

    docker network create -d bridge --internal --subnet=172.32.0.0/16 pkgnet  

NOTE: The --internal flag must **NOT** be used if access to the external LAN / WAN is required for the build.  This flag will isolate the build process to the **pkgnet** network **ONLY**, so all resources must be available on the **pkgnet** network.

The new network settings can be viewed by

    docker network inspect pkgnet

____

#### Create the pkgcache volume ####
Create the _pkgcache_ volume as follows:

    docker volume create pkgcache

The volumes on the docker host can be listed with 

    docker volume ls

and viewed with

    docker volume inspect pkgcache

----  

### Simple, so far. ###  
Now it gets easier.  

----

### Get the docker images ###
Pull down the **earthwalksoftware/alpine-nginx** image from docker and re-tag it with a shorter name:  

    docker pull earthwalksoftware/alpine-nginx:latest
    docker tag earthwalksoftware/alpine-nginx:latest alpine-nginx:latest
    docker rmi earthwalksoftware/alpine-nginx:latest  

Also, pull down the **nimmis/alpine-micro:3.7** image from docker and re-tag it with a shorter name:  

    docker pull nimmis/alpine-micro:3.7
    docker tag nimmis/alpine-micro:3.7 alpine-micro:latest
    docker rmi nimmis/alpine-micro:3.7  

----

### Create containers from the images ###  
Now that the images are loaded, they can be turned into the containers that are required.  

#### Create a _pkgcache_ client ####  
Now, create an **alpine-micro** container with access to _pkgcache_ and the internet via _wget_ or _curl_:  

    docker run -it \
               --rm \
               --mount source=pkgcache,target=/pkgcache \
               --network=pkgnet \
               --name=pkgcli \
           alpine-micro:3.7 /bin/ash  

When the **#** prompt appears, you are connected to _pkgcache_ (the name given to **alpine-micro**) as _root_ and should be able to access the _pkgcache_ volume:  

    ls /pkgcache  

Since this is the first access to the _pkgcache_, the cache should be empty.  

#### Create _pkgnginx_ ####  

    docker run -d \
               --restart unless-stopped \
               --mount source=pkgcache,target=/usr/share/nginx/html \
               --network=pkgnet \
               --name=pkgnginx \
           alpine-nginx  

Checking the docker run schedule should show a running **alpine-nginx** named _pkgnginx_  

    docker ps -a  

The newly created _pkgcache_ docker volume is mounted on the html directory in _pkgnginx_, at _/usr/share/nginx/html_, allowing information stored in **/pkgcache** to be served instead of whatever is in the default html directory.  

____  

### Test the connection ###  
Copy a file to the _pkgcache_.  

    cp /boot.sh /pkgcache  

A listing will show the file in the _pkgcache_ volume.  

Using _alpine-micro_ for a client, we’ll attempt to download _boot.sh_ to the _root_ (current) directory from _pkgnginx_:  

    wget http://pkgnginx:8100/boot.sh  

The requested _boot.sh_ file should now be in the current (_/root_) directory.  

----  

### A real-life example. ###  

We can use the basic cache system that was just created to provide a cached-file "plug-in" to a Dockerfile to make it possible to pull a file into the running Docker build process by utilizing an **http** server and Docker volumes.  This is more elegant than downloading the file and adding it to the Docker container source before building it, and it is more maintainable than a manual solution.  

The **NGINX** server in an **alpine-micro** container has a very small footprint, less than **18 MB**, loads quickly, and is perfect for embedded services such as the _pkgcache_ "plug-in" cache server.  It can be downloaded, built and run very quickly and automatically removed by terminating the _pkgnginx_ server.  And, it can all be done from a simple script.

----  

#### A sample plug-in ####  

We will develop a method of deploying _pkgcache_ in a real project.  

During the Docker build of the _earthwalksoftware/debian-libreoffice_, it is necessary to download a rather large tarball from the _Libre Office_ download site.  One of the requirements of the _debian-libreoffice_ project is to download the file directly from the _Libre Office_ servers during the Docker build, so this file must be re-loaded for each test of the build.  

During the container development, In order to reduce the overall network load on both the _Libre Office_ servers and the local Internet link, the file will be downloaded once to the local Docker host _pkgcache_, then built by transferring the cached-file to the Docker build process.

----

#### Parsing the URL ####

The source for LibreOffice 5.4.4 for Debian 9 is available from the _Libre Office_ download site:  

http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64/LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz  

We can break the URL up into 2 fields:  

- **OPKG**  
This is the package name, **LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz** and appears at the end of the URL.  

- **OHOST**  
This is everything before the package name in the URL: **http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64**  

We also need the name of the installation directory in the tar file.

- **ODIR**  
This is the installation directory, **LibreOffice_5.4.4.2_Linux_x86-64_deb**.  It can be determined at the _LibreOffice_ download site, or from inspecting the tar file (tar -t): it occurs between **libreoffice** and **DEBS** in the installation directory path.  

In the **released** Docker image source, the "plug-in" is disabled, and the needed resource will download directly from the original source site _during_ the build, using the settings determined above.  

In the **development** Dockerfile, the "plug-in" is enabled, and the needed resource will download from the _pkgcache_.  In this case, the url is **http://pkgnginx/LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz**, and the breakdown of the URL is the same as above, except for the **OHOST** setting:  

- **OPKG**  
**LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz**  

- **OHOST**  
**http://pkgnginx**  

- **ODIR**  
**LibreOffice_5.4.4.2_Linux_x86-64_deb**  

____

#### Sample Segment ####  

This is a segment of the **released** Docker image source script for _earthwalksoftware/debian-libreoffice_:  

    ENV OHOST=http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64
    #ENV OHOST=http://pkgnginx

    ENV OPKG=LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz
    ENV ODIR=LibreOffice_5.4.4_Linux_x86-64_deb

    ENV OURL=${OHOST}/${OPKG}

    RUN mkdir -p /usr/local/share/libreoffice \
     && wget -qO- ${OURL} | tar xvz -C /usr/local/share/libreoffice \
     && dpkg -i /usr/local/share/libreoffice/${ODIR}/DEBS/*.deb \
     && rm -R /usr/local/share/libreoffice/${ODIR} 

Change the comment character as shown below for the **development** Dockerfile script:  

    #ENV OHOST=http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64
    ENV OHOST=http://pkgnginx  

----  

#### Steps to perform ####  

1. Install and start the _pkgcache_ components, above;  
2. Download the _Libre Office_ package directly to _/pkgcache_:  

----

    wget http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64/LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz -O  /pkgcache/LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz  

____

3. Exit _pkgcli_ and start _pkgnginx_, if it is not currently running.  
4. Apply the **Sample Segment** code (above) to the Dockerfile to build the **development** version;  
5. Run the Docker build (for the example above):
____  

    docker build --network=pkgnet -t LibreOffice:5.4.4 .

____  
6. (optional) Stop and remove _pkgnginx_.  

