--Grafana Installation--

cd /opt/install

--downloading source file--

wget -O grafana-gpg.key https://rpm.grafana.com/gpg.key

--key import--

rpm --import grafana-gpg.key

--adding Grafana repo--

vi /etc/yum.repos.d/grafana.repo

Adding:


[grafana]
name=Grafana OSS
baseurl=https://rpm.grafana.com
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://rpm.grafana.com/gpg.key
sslverify=1

--Installing Grafana--

dnf install grafana -y

--starting Grafana server--

systemctl enable grafana-server

systemctl start grafana-server

--Check status--

systemctl status grafana-server --no-pager

ss -lntp | grep ':3000'

