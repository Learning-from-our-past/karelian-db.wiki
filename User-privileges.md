The database users have different roles which restrict their privileges in the database. In this page the different roles and their rights listed. Each database user has some of the roles described below. In case you need extra rights, ask about it in the [Slack](learningfromourpast.slack.com)

## Query rights

| Table Role | researcher | kaira |
| ---------- | ---------- | ----- |
| Child | SELECT, UPDATE | SELECT, INSERT, UPDATE, DELETE |
| LivingRecord | SELECT | SELECT, INSERT, UPDATE, DELETE |
| Marriage | SELECT, UPDATE | SELECT, INSERT, UPDATE, DELETE |
| Page | SELECT, UPDATE | SELECT, INSERT, UPDATE, DELETE |
| Person | SELECT, UPDATE | SELECT, INSERT, UPDATE, DELETE |
| Place | SELECT, UPDATE | SELECT, INSERT, UPDATE, DELETE |
| Profession | SELECT, UPDATE | SELECT, INSERT, UPDATE, DELETE |

Users with *researcher* role can query and edit all tables except *LivingRecord* where only querying is enabled. Note that *researcher* does not have rights to **delete** or **insert** new rows to the tables. Support for adding and deleting the data will be later possible for *researcher* role.

For uninitiated to SQL, *SELECT* means one can search and read the data (querying). *UPDATE* means one can change the existing data on rows (for example change the birth date of a person). *INSERT* and *UPDATE* mean adding and removing rows of data from the db.

## Database schema modifications 
Adding, removing or altering columns in database schema are possible only for database admin and should be done via properly designed migrations. If you think you need new columns of data to the database we can discuss about it in Slack and how to best implement it to the database. 
