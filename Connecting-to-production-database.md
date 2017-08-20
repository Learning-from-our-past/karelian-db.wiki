Central production server is running on servers of the University of Helsinki.

## VPN?
To access the server, you have to be in the university's network or use VPN. Instructions for the VPN setup can be found from [here](https://helpdesk.it.helsinki.fi/ohjeet/tuki-ja-neuvonta/ohjeistus/yliopiston-palvelujen-etakaytto) or by contacting university's it-helpdesk. You'll need to install the *[Pulse Secure](https://helpdesk.it.helsinki.fi/ohjeet/kirjautuminen-ja-yhteydet/verkkoyhteydet/vpn-yhteys-kotikoneella-pulse-securen-asennus-winmac)* software.

## Connecting
After you are in University of Helsinki's intranet, you can contact to database with following details:
```
host: karelia-17.it.helsinki.fi
port: 5432
username: <your user name for database>
password: <your password for database>
```
Username and password will be created for you on request. Ask about them in [Slack](learningfromourpast.slack.com) or via email.

If you use *R* or some other programming language to access the data please **DO NOT** save your password into your source code! Preferably use [PGPASSFILE](https://www.postgresql.org/docs/9.6/static/libpq-pgpass.html) with your software if possible. Find out yourself how to use it with the client program/programming language of your choice (R, Python) or ask help on Slack.

## Connecting with Microsoft Access
### ODBC-drivers

1. Check is your MS Access 32bit or 64bit version. This can be seen in *File > Account > About Access*. 
2. Download and install the Postgres [ODBC-drivers](https://www.postgresql.org/ftp/odbc/versions/msi/). Select one from the list with name *psqlodbc_09_06_0400-XX.zip* where **XX** is x64 if your Access version was *64bit* and x86 if your Access version is 32bit. Here is a direct links for the drivers:
  * [Drivers for 32bit version](https://ftp.postgresql.org/pub/odbc/versions/msi/psqlodbc_09_06_0410-x86.zip)
  * [Drivers for 64bit version](https://ftp.postgresql.org/pub/odbc/versions/msi/psqlodbc_09_06_0410-x64.zip)
3. Extract zip file and install the drivers.
4. Open ODBC Drivers (ODBC-tietolähteet in Finnish) from startup menu
5. Select "Käyttäjätietolähde" tab and click "Lisää" and select *PostgreSQL Unicode" from the list (again x64 might be x86 if you installed 32bit version of drivers)
6. Fill in the connection details:

* Data Source: just a name for the source. Name however you like
* Database: *learning-from-our-past*
* Server: *karelia-17.it.helsinki.fi*
* User name: your username
* SSL mode: *require*
* Port *5432*
* Password: your password

7. Click test to see if the connection worked.
8. Click "Datasource" button and uncheck "Bools as char" checkbox.
9. Click on "page 2" and check "True is -1" and uncheck "updateable cursors". Click ok and save the changes.

