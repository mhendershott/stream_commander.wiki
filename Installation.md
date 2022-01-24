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

### Configure Database and User

#### Import SQL File for DB Structure
From your stream_commander directory you can import the SQL files directly to create the DB structure.

**WARNING:** This step will DROP (aka DELETE) any database that exists with the name `player`  BE SURE this won't overwrite any existing DB of the same name before continuing

    sudo mysql -u root < CreateDB.sql

#### Create DB User
**Note:** You should edit the createUSER.sql file to set unique and strong DB credentials.
    sudo mysql -u root < createUSER.sql


### Setup Configuration file

    cp config.php.example config.php

Edit the configuration file  to update the Web Server Configuration section with your new password and username for the DB

    // Web Server Configuration
    $dbuser = "dbuser"; // provide your database username
    $dbpass = "mypassword"; //provide you database password
    $dbname = "player"; //provide your database name
    $dbhost = "localhost";

Ignore the rest of the file related to ServiceNow configuration, if that still exists when you read this :)

## OBS Setup

### Media player Overlay
Each scene that would like to play audio or video assets, must have a browser source added pointing to

   

#### Source Settings
__URL__ = https://\<yourWEbhost\>/stream_commander/q.php?streamID=\<uniqueID\>   
__Width & Height__ = <Your scene dimensions>   
__Shutdown Source When not Active__ = True (checked)   
__Refresh browser when source becomes active__ = True (Checked)   

### Scene Switcher
Each scene that would like to enable switching on should have it's *OWN version* of the switcher browser source.
Using the same source on multiple scenes may cause undesired behaviour.



#### Browser Source Settings
__URL__ = https://\<yourWEbhost\>/OBS_Switcher.php?streamID=\<uniqueID\>   
__Shutdown Source When not Active__ = True (checked)   
__Refresh browser when source becomes active__ = True (Checked)   
__Page Permissions__ = Advanced access to OBS   