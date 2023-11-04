## installation
* ~# `apt install -y ulogd2`
#### plugin for sqlite3 logging
* ~# `apt install -y ulogd2-sqlite3`

***

## send from NFTables
* \<some-action> log [\"prefix\"] **group \<N>**

## /etc/ulog.conf
### logging in TEXT
    stack=log01:NFLOG,base1:BASE,ifi1:IFINDEX,ip2str1:IP2STR,print1:PRINTPKT,emu01:LOGEMU
    [log01]
    group=1
    [emu01]
    file="/var/log/ulog/01-attackLoopback.log"
    sync=1

### logging in SQLite3
    stack=log02:NFLOG,base1:BASE,ifi1:IFINDEX,ip2str1:IP2STR,sqlite_02:SQLITE3
    [log02]
    group=2
    [sqlite_02]
    table="tableName"
    db="/var/log/ulog/2x-sqlite3.db"

