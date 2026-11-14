mkdir -p /opt/install
cd /opt/install

--download Prometheus--
wget https://github.com/prometheus/prometheus/releases/download/v3.7.0/prometheus-3.7.0.linux-amd64.tar.gz

--unzip downloaded file--
tar -xzf prometheus-3.7.0.linux-amd64.tar.gz

--go to the unzipped directory--
cd /opt/install/prometheus-3.7.0.linux-amd64

--check the version--

./prometheus --version
./promtool --version

--User and group creation--

getent group prometheus >/dev/null || groupadd --system prometheus

id prometheus >/dev/null 2>&1 || \
useradd --system \
  --gid prometheus \
  --no-create-home \
  --shell /sbin/nologin \
  prometheus

--binaries installation--

cd /opt/install/prometheus-3.7.0.linux-amd64

install -o root -g root -m 0755 prometheus /usr/local/bin/prometheus

install -o root -g root -m 0755 promtool /usr/local/bin/promtool

--version check--

prometheus --version
promtool --version

--catalog creation--

mkdir -p /etc/prometheus
mkdir -p /var/lib/prometheus

--giving privileges--

chown root:prometheus /etc/prometheus
chmod 750 /etc/prometheus

chown prometheus:prometheus /var/lib/prometheus
chmod 750 /var/lib/prometheus

chown -R root:prometheus /etc/prometheus

--creating config file--

vi /etc/prometheus/prometheus.yml

Adding:


global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:

  - job_name: 'prometheus'
    static_configs:
      - targets:
          - '127.0.0.1:9090'

  - job_name: 'node'
    static_configs:
      - targets:
          - '172.26.17.39:9100'
        labels:
          server: 'ol8pgdb'

      - targets:
          - 'NEW_DB_IP:9100'
        labels:
          server: 'Computer287t'

  - job_name: 'postgres'
    static_configs:
      - targets:
          - '172.26.17.39:9187'
        labels:
          server: 'ol8pgdb'

      - targets:
          - 'NEW_DB_IP:9187'
        labels:
          server: 'Computer287t'


--changing privileges--

chown root:prometheus /etc/prometheus/prometheus.yml
chmod 640 /etc/prometheus/prometheus.yml

--checking configuration--

/usr/local/bin/promtool check config /etc/prometheus/prometheus.yml


--creating systemd's unit file--

vi /etc/systemd/system/prometheus.service

Adding:

[Unit]
Description=Prometheus Monitoring System
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple

ExecStart=/usr/local/bin/prometheus \
    --config.file=/etc/prometheus/prometheus.yml \
    --storage.tsdb.path=/var/lib/prometheus \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries \
    --web.listen-address=0.0.0.0:9090

Restart=on-failure
RestartSec=5s

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target

--starting Prometheus service--

systemctl daemon-reload

systemctl enable --now prometheus

systemctl status prometheus --no-pager

--checking readiness of Prometheus--

ss -lntp | grep ':9090'

curl -s http://localhost:9090/-/ready





