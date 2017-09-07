Before editing the data in the central server, please read the following guidelines to avoid loss of data or other problems.

# General information
## Relations
The database is a relation database which means that often rows in different tables are connected via id. For example person *A*, *B* and *C* might have a birth place *X*. Now if you change something in record of place *X* (lets say its name), this change obviously affects **all** of the persons *A*, *B* and *C* since each of them refer to the same row *X*. While usually this is not a problem, it is good to understand that your edits and fixes  will likely affect to multiple records in the database.

## I can't edit field X in table Y! What gives????
Please check the [user privileges](https://github.com/Learning-from-our-past/karelian-db/wiki/User-privileges) and see if you have rights for the table you are trying to edit. Usually there is a reason for not having rights to edit the table. Likely the edits will be overwritten by *Kaira* in next mass update or there is another technical reason for not allowing the change. If you are confused with this or think you need the privileges, just ask about it in Slack.

## I can't INSERT or DELETE rows
Yes, these actions are disabled for now until *Kaira* has support to recognize these changes properly. Note this limitation before changing the children records. However, this feature is coming later. If you are in need of this feature, ask about it in Slack and maybe we can prioritize it.

## How to "delete" invalid data?
Most of the tables contain at least some bogus data as a result of errors during the extraction process. If you think that the data row is invalid, set **invalidData** flag to **TRUE**. Then in your research, you have to filter out rows from tables which have invalidData set as true. Later on we can probably actually delete some of the data for real, but for now toggling one flag is enough. In case you accidentally set the flag true, you can just set it back false.

# Specific guidelines

## Child
When editing any row in *Child* table, you should **also update and check all the other Children in the same family.** In practice you should query all children with same parents and go through them and preferably check if there is any missing children (check the source text contents).

The reasoning for this is that because of technical reasons the *Kaira* during the database mass update checks if there is *any* manual changes in *any* children of a data entry. If it finds any change, none of the children are not updated even if new version of the *Kaira* would fix some properties of the children in the database. Therefore it is *in your responsibility to verify that all children are ok!*

### Specific explanation for this behavior
The reason for this behavior lies in how the children are updated in the database. If any changes are detected in any child, all existing children are deleted and replaced by new entries. Since count of kids and their ordering might change when the *Kaira* is developed further, we can't reliably connect data of a kid from json to specific existing record of a kid in database. Even *kairaId* won't work since they are assigned to children based on their order in the source text. While this likely stays constant, there might be a case where update to *Kaira* would result to new entry of kid (or removal of one) from the beginning of a child list, therefore changing the ids of all kids.  

## LivingRecord
This table is not editable for now since any changes to it would be overwritten by *Kaira* in next mass update. 