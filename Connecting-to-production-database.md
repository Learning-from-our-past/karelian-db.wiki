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
Access connects through ODBC-driver settings which takes the parameters listed above. More specific instructions will be added later.