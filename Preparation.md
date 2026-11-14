**PREPARATION**

--checking DB Server parameters--

echo "========== OPERATING SYSTEM =========="
cat /etc/os-release

echo "========== ARCHITECTURE =========="
uname -m
getconf LONG_BIT

echo "========== LINUX USERS =========="
id enterprisedb
id postgres 2>/dev/null

echo "========== EDB SERVICES =========="
systemctl list-units --type=service --all | grep -Ei 'edb|postgres'

echo "========== RUNNING POSTGRES PROCESSES =========="
ps -ef | grep -E '[e]db-postgres|[p]ostgres'

echo "========== LISTENING PORTS =========="
ss -lntp | grep -E ':(5432|5444|9100|9187)\b'

echo "========== EDB BINARIES =========="
ls -ld /usr/edb/as14/bin 2>/dev/null

--copying binaries of node_exporter and postgres_exporter to the target server temp folder--

scp root@172.26.17.39:/usr/local/bin/node_exporter \
    /tmp/exporters/

scp root@172.26.17.39:/usr/local/bin/postgres_exporter \
    /tmp/exporters/

--installing binaries--

install -o root -g root -m 0755 \
  /tmp/exporters/node_exporter \
  /usr/local/bin/node_exporter

install -o root -g root -m 0755 \
  /tmp/exporters/postgres_exporter \
  /usr/local/bin/postgres_exporter


--cheching version--

/usr/local/bin/node_exporter --version
/usr/local/bin/postgres_exporter --version