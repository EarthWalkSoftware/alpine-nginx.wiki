### LAMPS (Linux-Apache-Mariadb-Php-Subversion) in a group of docker Alpine Linux images
____
The purpose of the **earthwalksoftware/alpine-LAMPS** project is to provide a quick and reliable way to install and deploy **LAMPS** systems.  The plug-in architecture of Docker makes it possible to scale the installation to meet the needs of the user.

The alpine-LAMPS repository contains a group of shell scripts designed to install, setup and maintain a "latest" version of a LAMPS (Linux-Apache-MariaDB-Php-Subversion) server.  The following docker-based Alpine Linux images will be installed in Docker on a Linux host:

  - #### Apache 2.2 Web Server
    + from [nimmis/alpine-apache] (https://hub.docker.com/r/nimmis/alpine-apache/)
  - #### MariaDB Database Server (a MySql spin)
    + from [nimmis/alpine-mariadb] (https://hub.docker.com/r/nimmis/alpine-mariadb/)
  - #### PHP 7 or PHP 5 or both
    + from nimmis/alpine-apache-php7 (https://hub.docker.com/r/nimmis/alpine-apache-php7/)
    + from nimmis/alpine-apache-php5 (https://hub.docker.com/r/nimmis/alpine-apache-php5/)
  - #### Subversion Server (Apache2.2 + WebDAV + DAV-SVN)
    + from earthwalksoftware/alpine-svn (https://hub.docker.com/r/earthwalksoftware/alpine-svn/)
  - #### phpMyAdmin
    + from phpmyadmin/phpmyadmin (https://hub.docker.com/r/phpmyadmin/phpmyadmin/)  

All of these docker images are well documented and maintained on Docker Hub (hub.docker.com), with the source maintained on GitHub (github.com).  

The use of Alpine Linux and nimmis/alpine-micro containers (https://hub.docker.com/r/nimmis/alpine-micro/) keeps the docker image overhead to less than 600 MB.
