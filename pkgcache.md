
## Creating the pkgcache docker environment ##  

#### Create a user-defined network bridge. ####  
Enter the following command on the docker host console:  

    docker network create -d bridge --internal --subnet=172.32.0.0/16 pkgnet  

This will create a new _user-defined bridge_ network on subnet 172.32.0.0 for internal use only and named _pkgnet_.

An advantage of creating a new bridge network is that the containers on this bridge network can communicate using container _names_ instead of pre-defined ip addresses.  

If isolation from external networks is not required (e.g. - serving a **LAN** instead of just to the local docker host), leave off the _internal_ flag.  Choose an unused network ip address for the subnet, or the host won’t allow the network.

The new network settings can be view by

    docker network inspect pkgnet

#### Create the pkgcache volume ####
Create the _pkgcache_ volume as follows:

    docker volume create pkgcache

The volumes on the docker host can be listed with 

    docker volume ls

and viewed with

    docker volume inspect pkgcache

----  

#### Simple, so far. ####  
Now it gets easier.  

Pull down the **earthwalksoftware/alpine-nginx** image from docker and re-tag it for a smaller name:  

    docker pull earthwalksoftware/alpine-nginx:latest
    docker tag earthwalksoftware/alpine-nginx:latest alpine-nginx:latest
    docker rmi earthwalksoftware/alpine-nginx:latest  

Also, pull down the **nimmis/alpine-micro:3.7** image from docker and re-tag:  

    docker pull nimmis/alpine-micro:3.7
    docker tag nimmis/alpine-micro:3.7 alpine-micro:3.7
    docker rmi nimmis/alpine-micro:3.7  

Now that the images are loaded, they can be turned into the containers that are required.  First, start the ngnix server:

docker run -d \
                  -p 80:80 \
                  --restart unless-stopped \
                  --mount source=pkgcache,target=/usr/share/nginx/html \
                  --network=pkgnet \
                  --name=pkgnginx \
             alpine-nginx

Checking the docker run schedule should a running alpine-nginx named pkgnginx

docker ps -a	

Here, the newly created pkgcache docker volume is mounted on the html directory referenced to nginx, at /usr/share/nginx/html,  allowing information stored in /pkgcache to be served instead of whatever is in the default html directory.

The server can only be accessed on the pkgnet network, isolating the internal traffic from the external LAN connections.

Now, create an alpine-micro container with access to pkgcache and the internet via wget or curl (or nc):

docker run --name=pkgcache --rm --mount source=pkgcache,target=/pkgcache  --network=pkgnet -it alpine-micro:3.7 /bin/ash

When the # prompt appears, you are connected to pkgcache (the name given to alpine-micro) as root and should be able to access the pkgcache volume:

ls /pkgcache

Of course, at this time the cache is empty.  So, let’s copy something to it to look at.

cp /boot.sh /pkgcache

Now, listing should show the file in the pkgcache volume.

One of the reasons for using alpine-micro for a client is that it already has wget, curl and nc installed.  So, we’ll attempt to download boot.sh to the root (current) directory from pkgnginx:

wget http://pkgnginx/boot.sh

The requested boot.sh file should now be in the current (/root) directory.

Now, for a more real-to-life example.

We are all developing docker images for use on any linux host running docker (I hope), which means that the images need to be built and tested on multiple Linux operating systems (currently Alpine, CentOS, Debian, Fedora, Linux Mint, L/X/Ubuntu), and possibly on multiple releases of each.  Obviously, downloading once to the pkgcache, and then downloading from the local pkgnginx server is the better way to proceed.

So, basically, we need to create a pkgcache “plug-in” to use in the build of each container on a docker host.  Because of the small foot-print (pkgnginx = 17.2 MB, alpine–micro:3.7 = 8MB), pkgcache provides an easy to setup and use solution.

For development, the object will be downloaded once to pkgcache, then build by downloading from the local pkgnginx in the docker build.

The released docker image source will download directly from the object source during the build.

A sample plug-in

For the released Docker source, LibreOffice 5.4.4-2 for Debian 9 is available from the LibreOffice download site:

http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64/LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz

which resolves to the following fields:

HOST: http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64/
PKG:  LibreOffice_5.4.4_Linux_x86-64_deb.tar.gz
DIR:  LibreOffice_5.4.4.2_Linux_x86-64_deb 
DIR can be determined at the LibreOffice download site or from inspecting the tarfile (tar -t): it occurs between 'libreoffice' and 'DEBS' in the installation directory path.

For the development Docker source, LibreOffice 5.4.4-2 for Debian 9 is available from the pkgnginx download site:
 
http://pkgnginx/LibreOffice_5.4.4_Linux_x86-64_deb.tar.gzWe break this url down into the following pieces:

which resolves to the following fields:

HOST: http://pkgnginx
PKG:  (same as above)
DIR:  (same as above)

This is a segment of the source Dockerfile script:

ENV OHOST=http://mirror.switch.ch/ftp/mirror/tdf/libreoffice/stable/5.4.4/deb/x86_64
#ENV OHOST=http://pkgnginx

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


References:

Docker Docs:

Work with network commands;
Manage data in Docker;
Use volumes;




