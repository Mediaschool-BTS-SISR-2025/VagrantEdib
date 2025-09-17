# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Box Debian 12
  config.vm.box = "debian/bookworm64"
  # On désactive le dossier partagé par défaut (plus rapide/stable)
  config.vm.synced_folder ".", "/vagrant", disabled: true

  # === PARAMÈTRES À PERSONNALISER ===
  MON_IP  = "192.168.56.10"
  NODE_IP = "192.168.56.11"
  ALERT_EMAIL = "votre.boite@exemple.tld" # <-- change ceci

  # -------------------------
  # VM1 : monitor (stack complète)
  # -------------------------
  config.vm.define "monitor" do |monitor|
    monitor.vm.hostname = "monitor.mediaschool.local"
    monitor.vm.network :private_network, ip: MON_IP

    monitor.vm.provider :virtualbox do |vb|
      vb.memory = 2048
      vb.cpus   = 2
    end

    monitor.vm.provision "shell", inline: <<-'SHELL'
set -euo pipefail
export DEBIAN_FRONTEND=noninteractive

MON_IP="__MON_IP__"
NODE_IP="__NODE_IP__"
ALERT_EMAIL="__ALERT_EMAIL__"

# 1) Hostname & /etc/hosts
cat >/etc/hosts <<EOF
127.0.0.1   localhost
${MON_IP}   monitor.mediaschool.local monitor
${NODE_IP}  node1.mediaschool.local node1
EOF

# 2) Paquets de base
apt-get update -y
apt-get upgrade -y
apt-get install -y chrony curl wget unzip tar jq ufw ca-certificates gnupg debconf-utils mailutils stress-ng apt-transport-https

systemctl enable --now chrony

# 3) Pare-feu (UFW)
ufw --force reset
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp                          # ssh si besoin
ufw allow 9090/tcp                        # Prometheus
ufw allow 9093/tcp                        # Alertmanager
ufw allow 3000/tcp                        # Grafana
ufw allow from ${NODE_IP} to any port 9100 proto tcp  # Node exporter (node1 -> monitor)
ufw allow from ${MON_IP}  to any port 9100 proto tcp  # Node exporter local
ufw allow out 25/tcp                      # SMTP sortant via Postfix
ufw --force enable

# 4) Node Exporter (sur monitor aussi)
NODE_EXPORTER_VER="1.7.0"
id node_exporter &>/dev/null || useradd --no-create-home --shell /usr/sbin/nologin node_exporter
cd /tmp
wget -q https://github.com/prometheus/node_exporter/releases/download/v${NODE_EXPORTER_VER}/node_exporter-${NODE_EXPORTER_VER}.linux-amd64.tar.gz
tar xzf node_exporter-${NODE_EXPORTER_VER}.linux-amd64.tar.gz
mv node_exporter-${NODE_EXPORTER_VER}.linux-amd64/node_exporter /usr/local/bin/
rm -rf node_exporter-${NODE_EXPORTER_VER}.linux-amd64*

cat >/etc/systemd/system/node_exporter.service <<'EOF'
[Unit]
Description=Prometheus Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now node_exporter

# 5) Prometheus
PROM_VER="2.54.1"
id prometheus &>/dev/null || useradd --no-create-home --shell /usr/sbin/nologin prometheus
mkdir -p /etc/prometheus /var/lib/prometheus
cd /tmp
wget -q https://github.com/prometheus/prometheus/releases/download/v${PROM_VER}/prometheus-${PROM_VER}.linux-amd64.tar.gz
tar xzf prometheus-${PROM_VER}.linux-amd64.tar.gz
cd prometheus-${PROM_VER}.linux-amd64
mv prometheus promtool /usr/local/bin/
mv consoles console_libraries /etc/prometheus/
cd .. && rm -rf prometheus-${PROM_VER}.linux-amd64*

cat >/etc/prometheus/prometheus.yml <<'YAML'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alerts.yml

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'nodes'
    static_configs:
      - targets: ['monitor.mediaschool.local:9100','node1.mediaschool.local:9100']

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['localhost:9093']
YAML

cat >/etc/prometheus/alerts.yml <<'YAML'
groups:
  - name: tp-sisr-rules
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} down"
          description: "Prometheus ne peut plus joindre {{ $labels.instance }}"

      - alert: HighCPUUsage
        expr: avg by (instance) (1 - rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100 > 80
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "CPU élevé sur {{ $labels.instance }}"
          description: "Utilisation CPU > 80% depuis 2 min"
YAML

cat >/etc/systemd/system/prometheus.service <<'EOF'
[Unit]
Description=Prometheus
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
  --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
EOF

# 6) Alertmanager
AM_VER="0.27.0"
id alertmanager &>/dev/null || useradd --no-create-home --shell /usr/sbin/nologin alertmanager
mkdir -p /etc/alertmanager /var/lib/alertmanager
cd /tmp
wget -q https://github.com/prometheus/alertmanager/releases/download/v${AM_VER}/alertmanager-${AM_VER}.linux-amd64.tar.gz
tar xzf alertmanager-${AM_VER}.linux-amd64.tar.gz
cd alertmanager-${AM_VER}.linux-amd64
mv alertmanager amtool /usr/local/bin/
cd .. && rm -rf alertmanager-${AM_VER}.linux-amd64*

cat >/etc/alertmanager/alertmanager.yml <<EOF
route:
  receiver: 'mail'
  group_by: ['alertname','instance']
  group_wait: 10s
  group_interval: 1m
  repeat_interval: 1h

receivers:
  - name: 'mail'
    email_configs:
      - to: '${ALERT_EMAIL}'
        from: 'alertes@mediaschool.local'
        smarthost: 'localhost:25'
        require_tls: false
EOF

cat >/etc/systemd/system/alertmanager.service <<'EOF'
[Unit]
Description=Alertmanager
Wants=network-online.target
After=network-online.target

[Service]
User=alertmanager
Group=alertmanager
Type=simple
ExecStart=/usr/local/bin/alertmanager \
  --config.file=/etc/alertmanager/alertmanager.yml \
  --storage.path=/var/lib/alertmanager

[Install]
WantedBy=multi-user.target
EOF

# 7) Postfix (envoi sortant, écoute locale)
echo "postfix postfix/mailname string mediaschool.local" | debconf-set-selections
echo "postfix postfix/main_mailer_type string 'Internet Site'" | debconf-set-selections
apt-get install -y postfix
postconf -e 'inet_interfaces = loopback-only'
postconf -e 'myhostname = monitor.mediaschool.local'
postconf -e 'myorigin = mediaschool.local'
postconf -e 'mydestination = '
postconf -e 'relayhost = '
postconf -e 'compatibility_level = 3.6'
# Exemple si l'IPv6 casse l'envoi dans le labo :
postconf -e 'inet_protocols = ipv4'
systemctl restart postfix

# 8) Grafana
install -d /etc/apt/keyrings
wget -q -O - https://packages.grafana.com/gpg.key | gpg --dearmor >/etc/apt/keyrings/grafana.gpg
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://packages.grafana.com/oss/deb stable main" >/etc/apt/sources.list.d/grafana.list
apt-get update -y
apt-get install -y grafana

# Provisioning Grafana (datasource + dashboard)
install -d /etc/grafana/provisioning/datasources /etc/grafana/provisioning/dashboards /var/lib/grafana/dashboards

cat >/etc/grafana/provisioning/datasources/prometheus.yml <<'YAML'
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://localhost:9090
    isDefault: true
    editable: false
YAML

cat >/etc/grafana/provisioning/dashboards/dashboards.yml <<'YAML'
apiVersion: 1
providers:
  - name: 'Default'
    orgId: 1
    folder: ''
    type: file
    options:
      path: /var/lib/grafana/dashboards
YAML

cat >/var/lib/grafana/dashboards/tp-dashboard.json <<'JSON'
{
  "id": null,
  "title": "TP SISR - Supervision",
  "timezone": "browser",
  "schemaVersion": 39,
  "version": 1,
  "templating": {
    "list": [
      {
        "name": "instance",
        "type": "query",
        "datasource": "Prometheus",
        "query": "label_values(up, instance)",
        "includeAll": false,
        "refresh": 2
      }
    ]
  },
  "panels": [
    {
      "type": "timeseries",
      "title": "CPU %",
      "targets": [
        {"expr": "(1 - rate(node_cpu_seconds_total{mode=\"idle\",instance=~\"$instance\"}[2m])) * 100"}
      ]
    },
    {
      "type": "timeseries",
      "title": "RAM utilisée (MiB)",
      "targets": [
        {"expr": "(node_memory_MemTotal_bytes{instance=~\"$instance\"} - node_memory_MemAvailable_bytes{instance=~\"$instance\"})/1024/1024"}
      ]
    },
    {
      "type": "timeseries",
      "title": "Disque utilisé %",
      "targets": [
        {"expr": "100 - (node_filesystem_avail_bytes{fstype!~\"tmpfs|overlay\",mountpoint=\"/\",instance=~\"$instance\"} * 100) / node_filesystem_size_bytes{fstype!~\"tmpfs|overlay\",mountpoint=\"/\",instance=~\"$instance\"}"}
      ]
    },
    {
      "type": "timeseries",
      "title": "Réseau rx/tx (bytes/s)",
      "targets": [
        {"expr": "rate(node_network_receive_bytes_total{device!~\"lo\",instance=~\"$instance\"}[2m])"},
        {"expr": "rate(node_network_transmit_bytes_total{device!~\"lo\",instance=~\"$instance\"}[2m])"}
      ]
    }
  ]
}
JSON

systemctl daemon-reload
systemctl enable --now prometheus alertmanager grafana-server

# 9) Vérifs rapides
curl -fsSL http://localhost:9090/-/ready >/dev/null || echo "[WARN] Prometheus pas prêt"
curl -fsSL http://localhost:9093/-/ready >/dev/null || echo "[WARN] Alertmanager pas prêt"
curl -fsSL http://localhost:3000/api/health >/dev/null || echo "[WARN] Grafana pas prêt"
curl -fsSL http://localhost:9100/metrics >/dev/null || echo "[WARN] node_exporter pas joignable"

echo "[OK] monitor installé. Accès: http://${MON_IP}:9090 (Prometheus), :9093 (Alertmanager), :3000 (Grafana)"
SHELL
      # Injecte les variables dans le script inline
      monitor.vm.provision "shell", inline: "sed -i 's/__MON_IP__/#{MON_IP}/g;s/__NODE_IP__/#{NODE_IP}/g;s/__ALERT_EMAIL__/#{ALERT_EMAIL}/g' /tmp/vagrant-shell", privileged: true
    end

  # -------------------------
  # VM2 : node1 (exporter uniquement)
  # -------------------------
  config.vm.define "node1" do |node|
    node.vm.hostname = "node1.mediaschool.local"
    node.vm.network :private_network, ip: NODE_IP

    node.vm.provider :virtualbox do |vb|
      vb.memory = 1024
      vb.cpus   = 1
    end

    node.vm.provision "shell", inline: <<-'SHELL'
set -euo pipefail
export DEBIAN_FRONTEND=noninteractive

MON_IP="__MON_IP__"
NODE_IP="__NODE_IP__"

# 1) /etc/hosts
cat >/etc/hosts <<EOF
127.0.0.1   localhost
${MON_IP}   monitor.mediaschool.local monitor
${NODE_IP}  node1.mediaschool.local node1
EOF

# 2) Paquets de base
apt-get update -y
apt-get upgrade -y
apt-get install -y chrony curl wget tar ufw ca-certificates
systemctl enable --now chrony

# 3) Pare-feu (n'expose que node_exporter vers monitor)
ufw --force reset
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp
ufw allow from ${MON_IP} to any port 9100 proto tcp
ufw --force enable

# 4) Node Exporter
NODE_EXPORTER_VER="1.7.0"
id node_exporter &>/dev/null || useradd --no-create-home --shell /usr/sbin/nologin node_exporter
cd /tmp
wget -q https://github.com/prometheus/node_exporter/releases/download/v${NODE_EXPORTER_VER}/node_exporter-${NODE_EXPORTER_VER}.linux-amd64.tar.gz
tar xzf node_exporter-${NODE_EXPORTER_VER}.linux-amd64.tar.gz
mv node_exporter-${NODE_EXPORTER_VER}.linux-amd64/node_exporter /usr/local/bin/
rm -rf node_exporter-${NODE_EXPORTER_VER}.linux-amd64*

cat >/etc/systemd/system/node_exporter.service <<'EOF'
[Unit]
Description=Prometheus Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now node_exporter

curl -fsSL http://localhost:9100/metrics >/dev/null || echo "[WARN] node_exporter pas joignable"
echo "[OK] node1 prêt (Node Exporter sur ${NODE_IP}:9100)"
SHELL
      node.vm.provision "shell", inline: "sed -i 's/__MON_IP__/#{MON_IP}/g;s/__NODE_IP__/#{NODE_IP}/g' /tmp/vagrant-shell", privileged: true
    end
end
