## installation
### main package
* ~# `apt install -y sqlite3`
### plugin from ulogd2
* ~# `apt install -y ulogd2-sqlite3`

***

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

## manage records
* ### insert
  * \> INSERT INTO \<table> [(field1,field2..)]
  * \> VALUES ('value1','value2'..);
* ### show
  * \> .mode line/column/...
  * \> .header on/off
  * \> .width \<w1> \<w2> ...
  * \> SELECT * FROM \<table>

