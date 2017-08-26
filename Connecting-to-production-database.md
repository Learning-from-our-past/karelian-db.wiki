Central production server is running on servers of the University of Helsinki.

## VPN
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

If you use *R* or some other programming language to access the data please **DO NOT** save your password into your source code! Preferably use [PGPASSFILE](https://www.postgresql.org/docs/9.6/static/libpq-pgpass.html) with your software if possible. Find out yourself how to use it with the client program/programming language of your choice (R, Python) or ask help on Slack. Most of the clients work automatically with pgpass-file.

## Connecting with Microsoft Access
### ODBC-drivers

1. Check is your MS Access 32bit or 64bit version. This can be seen in *File > Account > About Access*. 
![](http://imgur.com/w40TrhE.png)
![](http://imgur.com/PgLxSEF.png)
2. Download and install the Postgres [ODBC-drivers](https://www.postgresql.org/ftp/odbc/versions/msi/). Select one from the list with name *psqlodbc_09_06_0400-XX.zip* where **XX** is x64 if your Access version was *64bit* and x86 if your Access version is 32bit. Here is a direct links for the drivers:
  * [Drivers for 32bit version](https://ftp.postgresql.org/pub/odbc/versions/msi/psqlodbc_09_06_0410-x86.zip)
  * [Drivers for 64bit version](https://ftp.postgresql.org/pub/odbc/versions/msi/psqlodbc_09_06_0410-x64.zip)
3. Extract zip file and install the drivers.
4. Open ODBC Drivers (ODBC-tietolähteet in Finnish) from startup menu
5. Select "Käyttäjätietolähde" tab and click "Lisää" and select *PostgreSQL Unicode" from the list (again x64 might be x86 if you installed 32bit version of drivers) 

![](http://imgur.com/TChvWRa.png)

6. Fill in the connection details:

![](http://imgur.com/v17zFiU.png)

* Data Source: just a name for the source. Name however you like
* Database: *learning-from-our-past*
* Server: *karelia-17.it.helsinki.fi*
* User name: your username
* SSL mode: *require*
* Port *5432*
* Password: your password

7. Click test to see if the connection worked.
8. Click "Datasource" button and uncheck "Bools as char" checkbox.

![](http://imgur.com/dKiMcwT.png)

9. Click on "page 2" and check "True is -1" and uncheck "updateable cursors". Click ok and save the changes.

![](http://imgur.com/x2zNMkq.png)

### Connecting with Access
After ODBC drivers have been set up, we only need to tell MS Access where to look for the data.

1. Create a new MS Access database.
2. Click "External Data" from top bar and select "ODBC Database" from toolbar.
3. In new dialog you have two choices:

![](http://imgur.com/vOAuX53.png)

* Import the source data into a new table in the current database: This essentially copies the data from central db to your local Access db. Any changes you make affect only your copy. Probably useful if you intend to manipulate the data a lot or need great amounts of it. 
* Link to the data source by creating a linked table: Data you see is the data in the central database. Any changes will affect to the central database. Nice for small queries and fixing the data. It is likely a good idea to avoid huge queries (such as pulling all persons from the database multiple times)

Select the option which suits your needs and click OK.

4. Select "Konetietolähde" tab (machine source) and select the data source you created before. In this case it is *KarelianDatabase* and click OK.

5. A list of tables available at the central database appears. Select all tables which begin with "siirtokarjalaisten_tie" or just those you are interested in and click ok.
6. Access asks you to select the field in table which corresponds an unique id. Usually this is the field *id* so select it. 

![](http://imgur.com/bkPfyDW.png)

7. Access should now show the tables on left. The globe icon means that the table is located in the remote database. Click table in the list to show and edit the data.

![](http://imgur.com/R0jmeIb.png)

### Show booleans as checkboxes
For some reason Access messes up the boolean values and shows them as 0 and -1. Here is how to change them to show as checkboxes instead.

1. Right click the table which contains boolean values on the left and select "Design view"
2. In design view select the field which has boolean value (Yes/No)

![](http://imgur.com/vehs6s1.png)

3. From the bottom of the screen select tab "Lookup" and select from drop down select "Check box". Now the boolean values should be shown as clickable check boxes in table view.