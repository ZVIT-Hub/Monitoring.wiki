**CONFIGURE POSTGRES_EXPORTER**

--creating a specific DB User with monitoring privileges--

psql

CREATE ROLE postgres_exporter
WITH LOGIN
NOSUPERUSER
NOCREATEDB
NOCREATEROLE
NOREPLICATION;

GRANT pg_monitor TO postgres_exporter;

--creating Linux user and group for postgres_exporter--

getent group postgres_exporter >/dev/null || \
groupadd --system postgres_exporter

id postgres_exporter >/dev/null 2>&1 || \
useradd --system \
  --gid postgres_exporter \
  --no-create-home \
  --shell /sbin/nologin \
  postgres_exporter

--creating user credentials' catalog--

install -d \
  -o root \
  -g postgres_exporter \
  -m 0750 \
  /etc/postgres_exporter

printf '%s\n' 'postgres_exporter' \
  > /etc/postgres_exporter/user

--giving privileges--

chown root:postgres_exporter /etc/postgres_exporter/user
chmod 640 /etc/postgres_exporter/user

--setting password securely--

read -rsp "Enter PostgreSQL exporter password: " PG_EXPORTER_PASSWORD
echo

--adding password to the password file--

vi /etc/postgres_exporter/password

Adding:
********

--setting privileges for password file--

chown root:postgres_exporter /etc/postgres_exporter/password
chmod 640 /etc/postgres_exporter/password

--checking the ability to read files by postgres_exporter user--

runuser -u postgres_exporter -- \
test -r /etc/postgres_exporter/user && echo "USER FILE: OK"

runuser -u postgres_exporter -- \
test -r /etc/postgres_exporter/password && echo "PASSWORD FILE: OK"


--creating configuration file for postgres_exporter--

/etc/postgres_exporter/postgres_exporter.env

Adding:

DATA_SOURCE_URI=127.0.0.1:5444/postgres?sslmode=disable
DATA_SOURCE_USER_FILE=/etc/postgres_exporter/user
DATA_SOURCE_PASS_FILE=/etc/postgres_exporter/password

--adding privileges--

chown root:postgres_exporter /etc/postgres_exporter/postgres_exporter.env
chmod 600 /etc/postgres_exporter/postgres_exporter.env

--for not getting notifications about absence of postgres_exporter.yml file creating it--

cat > /etc/postgres_exporter/postgres_exporter.yml <<'EOF'
auth_modules: {}
EOF

--adding privileges--

chown root:postgres_exporter /etc/postgres_exporter/postgres_exporter.yml
chmod 640 /etc/postgres_exporter/postgres_exporter.yml

--creating unit file--

vi /etc/systemd/system/postgres_exporter.service

Adding:


[Unit]
Description=Prometheus PostgreSQL Exporter
Wants=network-online.target
After=network-online.target

[Service]
Type=simple

User=postgres_exporter
Group=postgres_exporter

EnvironmentFile=/etc/postgres_exporter/postgres_exporter.env

ExecStart=/usr/local/bin/postgres_exporter \
    --config.file=/etc/postgres_exporter/postgres_exporter.yml \
    --web.listen-address=:9187 \
    --web.telemetry-path=/metrics \
    --collector.stat_statements

Restart=on-failure
RestartSec=5s

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target


--checking the ability to read files by postgres_exporter user--

runuser -u postgres_exporter -- \
test -r /etc/postgres_exporter/user && echo "USER: OK"

runuser -u postgres_exporter -- \
test -r /etc/postgres_exporter/password && echo "PASSWORD: OK"

runuser -u postgres_exporter -- \
test -r /etc/postgres_exporter/postgres_exporter.yml && echo "CONFIG: OK"

--starting postgres_exporter service--

systemctl daemon-reload
restorecon -v /usr/local/bin/postgres_exporter --for SELinux
systemctl enable --now postgres_exporter

--Checking status--
systemctl status postgres_exporter --no-pager

--checking system logs--

journalctl -u postgres_exporter -n 50 --no-pager



--checking postgres_exporter connection to database--

curl -s http://localhost:9187/metrics | grep '^pg_up'
