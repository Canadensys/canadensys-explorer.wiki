This guide will explain the steps to install the Explorer on your own server. Sadly, this is not as easy as it should be and installing all the software stack can be very time consuming depending of your environment. Try it at your own risk, but you can always contact us.

# Dependencies
In order to properly install the Explorer, you must install and configure the following software:
## Core system
* [Apache Server 2.2](http://httpd.apache.org/)
* [Tomcat 6](http://tomcat.apache.org/)
* [Postgresql 9.1](http://www.postgresql.org/)
* [Postgis 2.1](http://postgis.net/)

## Map support
* [Windshaft](https://github.com/Vizzuality/Windshaft) and all dependencies
* Canadensys [tile-server](https://github.com/Canadensys/tile-server), simple project to use Windshaft.

Windshaft relies on Node.js and since they are both under rapid development it is a good idea to use a version manager. We strongly advice you use [NVM (Node Version Manager)](https://github.com/creationix/nvm).
On Ubuntu, you might need to move the NVM line from .profile file to your .bashrc file see [Pull Request #320](https://github.com/creationix/nvm/pull/320).

Tested with node.js version **0.10.21**.

# Explorer setup
## Source
See how to setup the source code in the [Source setup](https://github.com/Canadensys/canadensys-explorer/wiki/SourceSetup) section.

## Database setup
For complete procedure, please refer to [PostgreSQL Setup](https://github.com/Canadensys/canadensys-explorer/wiki/PostgreSQL-Setup) section.

Database scripts are available in the [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access/tree/master/src/main/resources/script/occurrence) project.

## Configurations
1. Create the file `config/production/portal-config.properties` based on the `portal-config.properties.example` file.
1. The `config/production/version.properties` file is used to store the version of the application. This file will be automatically produced by the Gradle script when `buildProduction` target is used. The version of the application will be used to access resources like JavaScript and CSS files. This will force browsers to get the latest version of the files when a new version of the application is deployed.
1. Enable the logging, this might be useful if the application is not working as expected. Create the file `src/main/resources/log4j.properties` based on the `log4j.properties.example` file.

# Add data
The Explorer was built to work with data inserted by the [canadensys-harvester](https://github.com/Canadensys/canadensys-harvester) tool. The Explorer will work regardless the tool used to import the data as long as the database schema and rules are respected.
If you are confident about your data there is an alternative. You can use the [DarwinCoreArchive2SQL](http://code.google.com/p/canadensys/wiki/dwca2sql) tool to transfer you DarwinCore archive into the `occurrence_raw` table but you will have to write a simple program to fill the `occurrence` table. All the methods are available in the [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access/) project to load the raw model and save the occurrence model.
