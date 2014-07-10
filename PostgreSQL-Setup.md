Tested with PostgreSQL 9.1 and 9.3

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

Run all of them in psql:
```bash
sudo su postgres
psql -d dataportal -W -f create_occurrence_tables.sql
\q
```

## Allow connections
Adjust PostgreSQL [pg_hba.conf](http://www.postgresql.org/docs/9.1/static/auth-pg-hba-conf.html) file to reflect your setup.


