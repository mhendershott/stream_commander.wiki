# Installation

## Web Server


*NOTE: This will not be a full installation guide for how to install a web server.  This is meant only to point you in the right direction and cover off key dependencies.  You are responsible for final configuration and security policies required for your specific installation. *    

### Web server dependencies

The requirements for the web server are:
- Apache2
- MYSQL / MariaDB
- PHP 7.2+  (Other versions may work, but this is the design version)
- php-curl module 
- php-mysql module

On a Debian based Linux these can be installed with:

    sudo apt install apache2 mariadb-server php php-curl php-mysql


### Get Files

If you would like to install the files from git you must install it.

    sudo apt install git

Change to the web directory and clone the repository

    cd /var/www/html
    sudo git clone https://github.com/mhendershott/stream_commander.git

You should now have a stream_commander directory in your web structure.


## OBS Setup

TBD