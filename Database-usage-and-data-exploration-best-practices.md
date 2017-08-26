Here are some tips and advice on the usage of the database.

## Avoid doing very large queries needlessly
If possible, you should probably avoid pulling all of the data needlessly often since it is quite slow when the amount of data is large. Instead try to fetch all the data once and cache it some way (files, local database etc) to your local machine. For example, if you have a R script which first downloads the data and then does something to it, separate these scripts so that you can download everything *just once* and then work with the raw data rest of your work session without downloading it again every time you try your code.

## Data exploration tools
To explore the data in the database, the most efficient way is likely to do SQL queries to the database with some existing software. Some examples which should be good for this are:
* Microsoft Access, graphical UI to build SQL queries)
* [Datagrip](https://www.jetbrains.com/datagrip/), commercial (but good!) software to explore databases
* [Dbeaver](https://dbeaver.jkiss.org/), a free software (though slightly complex UI) to explore databases

To learn basics of SQL, check out [SQLZOO.net](http://sqlzoo.net/). With these tools and basic knowledge of SQL you can easily build ad-hoc queries to the data set to explore it. Some examples below:

```
-- Get all children whose father is Person with id of 6
select *
from siirtokarjalaisten_tie."Child"
where "fatherId" = 6
```
```
-- Get count of children per Person
select siirtokarjalaisten_tie."Person".id,
  (select count(*) from "Child" where "fatherId" = "Person".id or "motherId" = "Person".id) as children_count
from "Person";
```

Listed software also provide graphical tables of the data and way to export it to Excel files so it is easy to get the feel of the data from them.
