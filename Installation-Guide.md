This guide will explains the steps to install the Explorer on your own server.

# Dependencies
In order to properly install the Explorer, you must install and configure the following software:
## Core system
* [Apache Server 2.2](http://httpd.apache.org/)
* [Tomcat 6](http://tomcat.apache.org/)
* [Postgresql 9.1](http://www.postgresql.org/)

## Map support
* [Windshaft](https://github.com/Vizzuality/Windshaft) and all dependencies

# Explorer configuration
## Database setup
Simply run the script `createTablesPublicSchema-portal.sql` located in the `test/resources` folder.

## Core system
All configurations are located in the file `portal-config.properties`.

## Map support
The configure the map support you need to change the file `map-view.js`. In the function function `setupMap`, you will need to change the variable `tiler_domain` to your own domain.
