This guide will explains the steps to install the Explorer on your own server. Sadly, this is not as easy as it should be and installing all the software stack can be very time consuming depending of your environment. Try it at your own risk, but you can always contact us.

# Dependencies
In order to properly install the Explorer, you must install and configure the following software:
## Core system
* [Apache Server 2.2](http://httpd.apache.org/)
* [Tomcat 6](http://tomcat.apache.org/)
* [Postgresql 9.1](http://www.postgresql.org/)
* [Postgis 2.1](http://postgis.net/)

## Map support
* [Windshaft](https://github.com/Vizzuality/Windshaft) and all dependencies

# Explorer setup
## Source
[Source setup](https://github.com/Canadensys/canadensys-explorer/wiki/SourceSetup)

## Database setup
Database scripts are available in the [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access/tree/master/src/main/resources/script/occurrence) project.

## Configurations
1. Edit the file `portal-config.properties` to reflect your environment.
1. Change the variable `tiler_domain` to your own domain in the function `setupMap` of the file `map-view.js`.

# Add data
Unfortunately, the software to translate DarwinCore archive into the Explorer's database is not yet available on GitHub. If you are confident about your data there is an alternative. You can use the [DarwinCoreArchive2SQL](http://code.google.com/p/canadensys/wiki/dwca2sql) tool to transfer you DarwinCore archive into the `occurrence_raw` table. Then, you can write a simple program to fill the `occurrence` table. All the methods are available in the Explorer to load the raw model and save the occurrence model.
