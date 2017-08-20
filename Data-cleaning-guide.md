Before editing the data in the central server, please read the following guidelines to avoid loss of data or other problems.

# General information
## Relations
The database is a relation database which means that often rows in different tables are connected via id. For example person *A*, *B* and *C* might have a birth place *X*. Now if you change something in record of place *X* (lets say its name), this change obviously affects **all** of the persons *A*, *B* and *C* since each of them refer to the same row *X*. While usually this is not a problem, it is good to understand that your edits and fixes  will likely affect to multiple records in the database.

## I can't edit field X in table Y????
Please check the [user privileges](https://github.com/Learning-from-our-past/karelian-db/wiki/User-privileges) and see if you have rights for the table you are trying to edit. Usually there is a reason for not having rights to edit the table. Likely the edits will be overwritten by *Kaira* in next mass update or there is another technical reason for not allowing the change. If you are confused with this or think you need the privileges, just ask about it in Slack.

# 