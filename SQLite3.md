## simple startup
* ~$ echo .help | sqlite3 | less
* ~$ sqlite3 \<file.db>
  * \> .save \<file.db>
  * \> .quit

## manage tables
* ### create
  * \> CREATE TABLE \<table> (
  * ..> id INTEGER PRIMARY KEY AUTOINCREMENT,
  * ..> \<field> TEXT/VARCHAR(max)/INTEGER/etc
  * ..> );
* ### view
  * \> .tables
  * \> .schema
* ### delete
  * \> DROP TABLE \<table>

## SQL
