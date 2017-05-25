Below is a rough installation guide to install Postgres and required other tools to use the database with MS Access on your computer.

## Installation

1. Install Postgres 9.6 from https://www.postgresql.org/download/windows/
2. Download and install PostGIS 2.3.2 from http://postgis.net/windows_downloads/
3. Open psql and create new database:
`create database learning-from-our-past;`
3. After installation, restore db_dump with command like: `"F:\Program Files\PostgreSQL\9.6\bin\pg_restore" -j 10 -O -h localhost -d learning-from-our-past -U postgres karjala_dump
` and wait until it's done.
4. Download and install Postgres ODBC-drivers  from https://www.postgresql.org/ftp/odbc/versions/msi/

> Make sure to check if MS Access is 32bit or 64bit version. This can be seen in File > About. Install and use Postgres ODBC
drivers which are same version as Access!

5. Follow this in detail guide of setting up MSAccess and Postgres: https://astuntech.atlassian.net/wiki/display/ISHAREHELP/Connect+Microsoft+Access+to+PostgreSQL
or do the following:

6. To Windows start-up menu type "ODBC" and select "ODBC data sources (64bit)" program. 
7. Select "User DSN" tab and click "Add". From list select "PostgreSQL Unicode(x64)".
8. On next window give following details:

- Enter the details as follows:
- Data Source: use an appropriate name
- Database: learning-from-our-past
- Server: localhost
- User Name: postgres
- Description: n/a
- SSL Mode: disable
- Port: 5432
- Password: <password>
Ensure that you press Test to make sure your connection is valid and click save.

Then click "Datasource" button and on page 1 and 2 set settings as shown in screenshots or in [guide](http://www.postgresonline.com/journal/archives/24-Using-MS-Access-with-PostgreSQL.html) below.

9. Open MSAccess and create new database. Click "External Data" tab and select "ODBC Database". On new dialog
select "Link to the data source by creating a linked table".
10. Select "Machine Data Source" tab on next dialog and select data source you created in previous steps.
11. Select tables you want to link to MSAccess. It is good idea to select all except rows beginning with "extensions."
siirtokarjalaisten_tie prefixed tables contain the actual data.
12. Access will then ask to select unique record identifiers for couple of tables. Either select all fields or
"id". These are asked for VIEWS such as livingplace, spouseextended etc. 
13. All data should now be accessible in MSAccess.

For more detailed information, see this online article: http://www.postgresonline.com/journal/archives/24-Using-MS-Access-with-PostgreSQL.html

### Notes
For now one can't edit data through views such as livingplace, spouseextended etc. Those can be used for easier
querying but edits should be done through tables.

### dump
Dump with command something like:
`pg_dump -h localhost -d learning-from-our-past -U postgres --format=d --jobs=4 -f karjala_dump`

### restore

`pg_restore -j 10 -O -h localhost -d karjala -U postgres karjala_dump`

or if pg_restore is not in your path: `F:\Program Files\PostgreSQL\9.6\bin\pg_restore"`

### update your database
If you have the database already, you can update it from dump with:
```
dropdb -U postgres learning_from_our_past
createdb -U postgres learning_from_our_past
pg_restore -j 10 -O -h localhost -d learning_from_our_past -U postgres karjala_dump
```