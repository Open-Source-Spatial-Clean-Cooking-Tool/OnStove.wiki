## Exporting a PostgreSQL database
To export the database open a `cmd` or `bash` shell in the directory you want to save the database. Then run the following command:
```
pg_dump dbname | gzip > filename.gz
```
This will create a compressed version of the database.
To export only one table you can do:
```
pg_dump -t schemaname.tablename dbname | gzip > filename.gz
```
## Importing a PostgreSQL database
To import a database first create a new database in your local PostgreSQL by logging into the SQL shell and run:
```
CREATE DATABASE dbname;
```
You can also do this in a `cmd` or `bash` with:
```
createdb -U postgres dbname
```
Where `-U postgres` is to specify the user name.

After successfully creating the database, you can import the database file into it by running the following command from the shell:
```
gunzip -c filename.gz | psql dbname
```
## Sources
1. https://www.postgresql.org/docs/current/backup-dump.htm
1. https://www.postgresql.org/docs/9.0/sql-createdatabase.html
1. https://www.postgresql.org/docs/9.1/app-createdb.html