## -
* ~$ ip -c -br []

## address
* ~# ip addr add/del \<addr/mask> dev \<dev>
* ~# ip addr flush dev \<dev>

## route
* ~# ip rout flush cache
* ~# ip rout add/del/repl default dev \<dev>
* ~# ip rout add/del/repl default/\<subnet/mask> via \<addr> [dev \<dev>]
* ~# ip rout add/del/repl \<subnet/mask> via \<addr/mask> dev \<dev>

## link
### bridge
* ~# ip link add/del \<bridge> type bridge
* ~# ip link set dev \<dev> master \<bridge>
