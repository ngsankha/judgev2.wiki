After you receive the id for judging a program you need to pull it from the database and then tell the judge to do its work. For this you need to write a database handler. This simple template in the file `db-default.js` will help.

It has all the descriptions in the comments so one can easily modify it to their needs. Once you have a new database handler update the `dbHandler` field in `config.json`.

