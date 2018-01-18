
## pkgcache - a simple "plug in" for Docker build ##

----

In this exercise, you will create a simple _package server_ to provide an easy method for injecting non-repository packages into a Docker build process during the build utilizing an **NGINX** server container.  

The goals are to become familiar with the Docker _network_ and _volume_ commands, as well as to realize the versatility of _network bridges_.  

Refer to the following Docker documents:  

- [Work with network commands](https://docs.docker.com/engine/userguide/networking/work-with-networks/)  
- [Manage data in Docker](https://docs.docker.com/engine/admin/volumes/)  
- [Use volumes](https://docs.docker.com/engine/admin/volumes/volumes/)  

And to the following Docker Hub image descriptions:  

- [NGINX](https://hub.docker.com/_/nginx/)  
- [earthwalksoftware/alpine-nginx](https://hub.docker.com/r/earthwalksoftware/alpine-nginx/)  
- [nimmis/alpine-micro](https://hub.docker.com/r/nimmis/alpine-micro/)  

----

### Brief overview ###
Sometimes externally available files (e.g. tar, tgz, zip) are required to complete a Docker build process.  The task is to create a method, using only existing Docker containers and Docker resources, to add files to a file-cache and retrieve files from the file-cache into a running Docker build process.  This method will be able to run on all versions of Docker hosts, although additional setup may be required on SELinux, AppArmor and other "secure" Linux distributions.  

The following components will be used:  

- **pkgnet**  
A Docker _network bridge_ for communications between the various components.  

- **pkgcache**  
A Docker _volume_ for storing (caching) and retrieving the files.  This is the file-cache.  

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
7. A sample plug-in.

----

## Creating the pkgcache docker environment ##  

#### Create a user-defined network bridge. ####  
Enter the following command on the docker host console:  

    docker network create -d bridge --subnet=172.32.0.0/16 pkgnet  

This will create a new _user-defined bridge_ network on subnet **172.32.0.0** named _pkgnet_.  Choose an unused network ip address for the _subnet_, or the host won’t allow the network to be created (no overlaps of IP addressing with other subnets).  If isolation from external networks is required, include the _internal_ flag:  

    docker network create -d bridge --internal --subnet=172.32.0.0/16 pkgnet  

The new network settings can be viewed by

    docker network inspect pkgnet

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
Pull down the **earthwalksoftware/alpine-nginx** image from docker and re-tag it for a smaller name:  

    docker pull earthwalksoftware/alpine-nginx:latest
    docker tag earthwalksoftware/alpine-nginx:latest alpine-nginx:latest
    docker rmi earthwalksoftware/alpine-nginx:latest  

Also, pull down the **nimmis/alpine-micro:3.7** image from docker and re-tag:  

    docker pull nimmis/alpine-micro:3.7
    docker tag nimmis/alpine-micro:3.7 alpine-micro:3.7
    docker rmi nimmis/alpine-micro:3.7  

----

### Create containers from the images ###  
Now that the images are loaded, they can be turned into the containers that are required.  

#### Create _pkgnginx_ ####  

    docker run -d \
               -p 80:80 \
               --restart unless-stopped \
               --mount source=pkgcache,target=/usr/share/nginx/html \
               --network=pkgnet \
               --name=pkgnginx \
           alpine-nginx  

Checking the docker run schedule should show a running **alpine-nginx** named _pkgnginx_  

    docker ps -a  

The newly created _pkgcache_ docker volume is mounted on the html directory in _nginx_, at _/usr/share/nginx/html_, allowing information stored in **/pkgcache** to be served instead of whatever is in the default html directory.  

#### Create a _pkgcache_ client ####  
Now, create an **alpine-micro** container with access to _pkgcache_ and the internet via _wget_ or _curl_:  

    docker run --name=pkgcache \
               --rm \
               --mount source=pkgcache,target=/pkgcache \
               --network=pkgnet \
               -it \
           alpine-micro:3.7 /bin/ash  

When the **#** prompt appears, you are connected to _pkgnginx_ (the name given to **alpine-micro**) as root and should be able to access the _pkgcache_ volume:  

    ls /pkgcache  

Since this is the first access to the _pkgcache_, the cache should show 2 html files, originally in the _pkgnginx_ html directory.  

____  

### Test the connection ###  
Copy a file to the _pkgcache_.  

    cp /boot.sh /pkgcache  

Now, listing should show the file in the _pkgcache_ volume.  

One of the reasons for using _alpine-micro_ for a client is that it already has _wget_ and _curl_ installed.  So, we’ll attempt to download _boot.sh_ to the root (current) directory from _pkgnginx_:  

    wget http://pkgnginx:8100/boot.sh  

The requested _boot.sh_ file should now be in the current (/root) directory.  

----  

### A real-life example. ###  

When developing Docker images for external consumption, they should be tested for compatibility with all Linux hosts running Docker, unless otherwise stated (e.g. - Only for use on Alpine Linux systems).  This means that the images need to be built and tested on multiple Linux operating systems (currently _Alpine Linux_, _CentOS_, _Debian_, _Fedora_, _Linux Mint_, _L/X/Ubuntu_), and possibly on multiple releases of each.  Obviously, downloading once to the _pkgcache_, and then downloading from the local _pkgnginx_ server is the better way to proceed.  

During the development of docker images, it is sometimes necessary to include external packages in the Docker build process.  
So, basically, we need to create a _pkgcache_ **plug-in** to use in the build of each container on a docker host.  Because of the small foot-print (_pkgnginx_ = 17.2 MB, _alpine–micro:3.7_ = 8 MB), _pkgcache_ provides an easy to setup and use solution.  

For **development**, the object will be downloaded once to _pkgcache_, then built by downloading from the local _pkgnginx_ in the docker build.  

In the **released docker image source**, the object will download directly from the original source site _during_ the build.  

----  

#### A sample plug-in ####  

For the released Docker source, LibreOffice 5.4.4-2 for Debian 9 is available from the LibreOffice download site:  

http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64/LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz  

which resolves to the following fields:  

    HOST: http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64/
    PKG:  LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz
    DIR:  LibreOffice_5.4.4.2_Linux_x86-64_deb  

**DIR** can be determined at the LibreOffice download site or from inspecting the tarfile (tar -t): it occurs between 'libreoffice' and 'DEBS' in the installation directory path.  

For the development Docker source, _LibreOffice 5.4.4-2_ for _Debian 9_ is available from the _pkgnginx_ download site:  

    http://pkgnginx/LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz  

which resolves to the following fields:   

    HOST: http://pkgnginx:8100
    PKG:  (same as above)
    DIR:  (same as above)  

This is a segment of the source Dockerfile script:  

    ENV OHOST=http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64
    #ENV OHOST=http://pkgnginx:8100

    ENV OPKG=LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz
    ENV ODIR=LibreOffice_5.4.4.2_Linux_x86-64_deb

    ENV OURL=${OHOST}/${OPKG}

    RUN mkdir -p /usr/local/share/libreoffice \
     && wget -qO- ${OURL} | tar xvz -C /usr/local/share/libreoffice \
     && dpkg -i /usr/local/share/libreoffice/${ODIR}/DEBS/*.deb \
     && rm -R /usr/local/share/libreoffice/${ODIR} 

Change the comment character as shown below for the development Dockerfile script:  

    #ENV OHOST=http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64
    ENV OHOST=http://pkgnginx

