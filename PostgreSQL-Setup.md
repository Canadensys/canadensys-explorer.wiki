Tested with PostgreSQL 9.1/9.3 and PostGIS 2.1.

## Installation
See instruction for your distribution [here](http://www.postgresql.org/download/)

## Create user and database
Switch system user to postgres
```bash
sudo su postgres
psql
CREATE USER webuser WITH PASSWORD 'change_Me';
CREATE DATABASE dataportal;
\q
```

## Import database structure
Download database scripts from our [canadensys-data-access](https://github.com/Canadensys/canadensys-data-access/tree/master/src/main/resources/script/occurrence) project.

```bash
wget https://raw.githubusercontent.com/Canadensys/canadensys-data-access/master/src/main/resources/script/occurrence/create_occurrence_tables.sql
wget https://raw.githubusercontent.com/Canadensys/canadensys-data-access/master/src/main/resources/script/occurrence/create_occurrence_tables_buffer_schema.sql
wget https://raw.githubusercontent.com/Canadensys/canadensys-data-access/master/src/main/resources/script/occurrence/create_geospatial_columns.sql
```

Import occurrence structure in psql:
```bash
sudo su postgres
psql -d dataportal -W -f create_occurrence_tables.sql
psql -d dataportal -W -f create_occurrence_tables_buffer_schema.sql
\q
```

## PostGIS
See instruction for your distribution [here](http://postgis.net/install).
Example on Ubuntu:
```bash
sudo add-apt-repository ppa:ubuntugis/ppa
sudo apt-get install postgresql-9.3-postgis-2.1
```

## PostgreSQL Extensions
Enable PostGIS and hstore extensions on the database:
```bash
sudo su postgres
psql -d dataportal -c "CREATE EXTENSION postgis;"
psql -d dataportal -c "CREATE EXTENSION hstore;"
```

Create geospatial columns in the database structure:
```bash
psql -d dataportal -W -f create_geospatial_columns.sql
```

## Allow connections
Adjust PostgreSQL [pg_hba.conf](http://www.postgresql.org/docs/9.1/static/auth-pg-hba-conf.html) file to reflect your setup. The content of the file will vary depending on the location of the web application and the database. Don't forget that JDBC connects using TCP/IP so your file must have a line to accept those.

Example for 127.0.0.1 :
```
# IPv4 local connections:
host    all             all             127.0.0.1/32            md5
```
Saying to accept TCP/IP connections from 127.0.0.1 from all users, on all databases using username/password (md5 encrypted).

Do not forget that
 > The first record with a matching connection type, client address, requested database, and user name is used to perform authentication. There is no "fall-through" or "backup": if one record is chosen and the authentication fails, subsequent records are not considered. If no record matches, access is denied.
