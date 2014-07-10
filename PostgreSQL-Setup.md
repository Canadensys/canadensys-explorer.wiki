Tested with PostgreSQL 9.1 and 9.3

## Installation
See instruction for your distribution [here](http://www.postgresql.org/download/)

## Create database user
Switch system user to postgres
```bash
sudo su postgres
psql
CREATE USER webuser WITH PASSWORD 'change_Me';
CREATE DATABASE dataportal;
\q
```

## Allow connections
Adjust PostgreSQL [pg_hba.conf](http://www.postgresql.org/docs/9.1/static/auth-pg-hba-conf.html) file to reflect your setup.
