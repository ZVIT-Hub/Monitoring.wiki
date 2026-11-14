**CONFIGURE NODE_EXPORTER**

--adding specific user and group for node_exporter--

getent group node_exporter >/dev/null || \
groupadd --system node_exporter

id node_exporter >/dev/null 2>&1 || \
useradd --system \
  --gid node_exporter \
  --no-create-home \
  --shell /sbin/nologin \
  node_exporter

--creating systemd service--

vi /etc/systemd/system/node_exporter.service

Adding:

[Unit]
Description=Prometheus Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple

ExecStart=/usr/local/bin/node_exporter \
    --web.listen-address=:9100 \
    --web.telemetry-path=/metrics

Restart=on-failure
RestartSec=5s
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target


--enabling and starting service with autostart mode--

systemctl daemon-reload

systemctl enable --now node_exporter

--checking service and listening port--

systemctl status node_exporter --no-pager
ss -lntp | grep ':9100'
