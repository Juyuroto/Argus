# HomeLab Monitoring

Dashboard centralisé pour surveiller en temps réel l'état de toute mon infrastructure (serveurs physiques, VM/LXC, services) sans avoir à se connecter en SSH sur chaque machine pour vérifier que tout va bien.

## Contexte

Mon infra tourne sur plusieurs machines physiques différentes (Dell, HP, PC gamer) réparties entre un cluster Proxmox et des serveurs standalone, le tout segmenté en VLAN via pfSense. Le but de ce projet est simple : avoir une vue unique, en temps réel, de la santé de tout ce petit monde (CPU, RAM, disque, réseau, disponibilité des services), avec des alertes automatiques en cas de problème.

La stack de monitoring tourne sur un **PC physique dédié**, séparé du cluster Proxmox qu'elle surveille — si le cluster tombe, le monitoring doit continuer à fonctionner et à alerter.

## Stack utilisée

- **Prometheus** — Collecte et stockage chronologique des métriques
- **Grafana** — Visualisation et graphiques / dashboards
- **Alertmanager** — Gestion, regroupement et routage des alertes (envoi d'e-mails)
- **pve-exporter** — Exportateur dédié à l'API Proxmox VE (état du cluster, nœuds, stockage, VMs/LXCs)
- **node-exporter** — Métriques système bas niveau (OS Linux, hôtes Proxmox, pfSense, PC local)
- **cAdvisor** — Analyse des performances et de la consommation des conteneurs Docker de la stack elle-même
- **Docker / Docker Compose** — Orchestration globale de la stack de monitoring

## Infra concernée

- **pfSense** (routage / VLAN 10 admin - VLAN 20 serveurs)
- **VLAN 20 (Compute / Hyperviseurs) :**
  - **Cluster Proxmox (4 nœuds) :** DELL PowerEdge R340, DELL PowerEdge R710, HP ProLiant DL360 G7, Acer Predator Orion 3000
  - **Hôte autonome :** HP ProLiant DL380p G8 (TrueNAS)
- **VLAN 10 (Management & Administration) :**
  - **Monitoring PC :** Machine physique dédiée hébergeant la stack Docker de surveillance
  - **pfSense :** Pare-feu / Routeur principal

```markdown
                        +-----------------------------------+
                        |         Grafana (3000)            |
                        +-----------------+-----------------+
                                          |
                                          | Requêtes / Dashboards
                                          v
                        +-----------------------------------+
                        |        Prometheus (9090)          |
                        +--+-----------+-----------+-----+--+
                           |           |           |     |
            +--------------+           |           |     +---------------+
            | Alertes                  |           |                     | Scrape
            v                          |           |                     v
    +---------------+                  |           |             +---------------+
    | Alertmanager  |                  |           |             |   cAdvisor    |
    |  (Port 9093)  |                  |           |             |  (Port 8080)  |
    +-------+-------+                  |           |             +-------+-------+
            |                          |           |                     |
            | Discord                  |           |                     | Docker Socket
            v                          |           |                     v
    +---------------+                  |           |             +---------------+
    | Relais Discord|                  |           |             |  Conteneurs   |
    |(Notifications)|                  |           |             | Docker Locaux |
    +---------------+                  |           |             +---------------+
                                       |           |
                        Scrape (API)   |           | Scrape (Direct)
                                       v           v
                        +------------------+---+-------------------+
                        |   pve-exporter   |   |   node-exporter   |
                        |   (Port 9221)    |   |    (Port 9100)    |
                        +--------+---------+---+--------+----------+
                                 |                      |
                      API Proxmox|                      | Métriques Système
                      (Port 8006)|                      | (CPU/RAM/Disque)
                                 v                      v
                        +------------------------------------------+
                        |         Infrastructure Surveillée        |
                        |  - 4x Nœuds Proxmox                      |
                        |  - 1x Hôte TrueNAS                       |
                        |  - Toutes les VMs                        |
                        |  - Routeur pfSense                       |
                        |  - PC Monitoring lui-même                |
                        +------------------------------------------+
```

> **Note sur le relais Discord** : Je ne vais pas faire le fichier `alertmanager.yml` maintenant, car j'ai d'autres projet à côté.

---

## Étapes de mise en place pour le datacenter Proxmox

### 1. Création d'un utilisateur dédié dans Proxmox

Dans **Datacenter → Permissions → Users**, création d'un utilisateur `Monitoring@pam` dédié à la surveillance, séparé de `root`, pour ne pas exposer un compte admin complet.

![Création Utilisateur](./pictures/1.monitoring-user.png)

### 2. Création des droits pour l'utilisateur Monitoring

Dans **Datacenter → Permissions**, création des droits utilisateur pour `Monitoring@pam`, on va donc lui mettre le rôle PVEAuditor sur le chemin /, un rôle en lecture seule qui donne accès à toutes les métriques du cluster sans droit de modification.

![Permissions Utilisateur](./pictures/2.monitoring-permission.png)

### 3. Création du token API

Dans **Datacenter → Permissions → API Token**, on créé un token API généré pour l'utilisateur `Monitoring@pam!exporter`, afin que l'exporter puisse s'authentifier sans mot de passe en clair.

![Permissions Utilisateur](./pictures/3.monitoring-api-token.png)

### 4. Token API

Une fois la création du token API, on a un token secret, qu'il faut gardé `secret`

![Permissions Utilisateur](./pictures/4.secret-token.png)

### 5. Création des droits pour le token

Dans **Datacenter → Permissions**, création des droits utilisateur pour `Monitoring@pam!exporter`, on va donc lui mettre le rôle PVEAuditor comme se qu'on avait pour l'utilisateuur de base sur le chemin /.

![Permissions Utilisateur](./pictures/5.api-token-permission.png)

---

## Préparation du PC Monitoring

### 1. Choix et installation de l'OS — Ubuntu Server

[Télécharger Ubuntu Server (dernière LTS)](https://ubuntu.com/download/server)

Suivre les démarches d'installation standard (partitionnement par défaut, SSH activé à l'installation, pas d'environnement graphique).

### 2. Mise à jour du système et outils de base

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git nano htop net-tools ca-certificates gnupg ufw
```

### 3. Installation de Docker Engine & Docker Compose

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker $USER
newgrp docker
```

### 4. Installation de node-exporter (métriques du PC Monitoring lui-même)

```bash
sudo apt install -y prometheus-node-exporter
```

### 5. Activer et vérifier les services

```bash
sudo systemctl enable --now docker
sudo systemctl enable --now prometheus-node-exporter

sudo systemctl status docker
sudo systemctl status prometheus-node-exporter
```

### 6. Configuration réseau (IP statique, VLAN 10)

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
      addresses: [192.168.10.50/24]
      routes:
        - to: default
          via: 192.168.10.1
      nameservers:
        addresses: [192.168.10.1]
```

```bash
sudo netplan apply
```

### 7. Pare-feu local (ufw)

```bash
sudo ufw allow 22/tcp
sudo ufw allow 3000/tcp
sudo ufw allow 9090/tcp
sudo ufw allow 9093/tcp
sudo ufw enable
```

---

## Installation de node_exporter sur les machines distantes

À répéter sur chacun des 4 nœuds Proxmox (R340, R710, DL360 G7, Acer Predator Orion 3000) ainsi que sur l'hôte TrueNAS :

```bash
cd /tmp
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvf node_exporter-1.8.2.linux-amd64.tar.gz
mv node_exporter-1.8.2.linux-amd64/node_exporter /usr/local/bin/
rm -rf node_exporter-1.8.2.linux-amd64*
useradd --no-create-home --shell /usr/sbin/nologin node_exporter

cat > /etc/systemd/system/node_exporter.service << 'SERVICE'
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
SERVICE

systemctl daemon-reload
systemctl enable --now node_exporter
```

### Cas particulier — pfSense

pfSense étant basé sur FreeBSD, l'installation diffère des nœuds Linux : passer par `pkg` ou le gestionnaire de paquets pfSense (Telegraf, disponible en package officiel) plutôt que le binaire Linux ci-dessus. **À valider et documenter une fois testé.**

---

## Préparation des fichiers de configuration

Sur le PC Monitoring, l'arborescence des fichiers de configuration est la suivante :

```plaintext
/opt/monitoring/
├── .env
├── docker-compose.yml
├── pve.yml
├── alertmanager.yml
└── prometheus/
    ├── prometheus.yml
    └── alert_rule.yml
```

- Contenu du fichier : [docker-compose.yml](./docker-compose.yml)
- Contenu du fichier : [pve.yml](./pve.yml)
- Contenu du fichier : [prometheus.yml](./prometheus/prometheus.yml)
- Contenu du fichier : [alert_rule.yml](./prometheus/alert_rule.yml)
- Contenu du fichier : [alertmanager.yml](./alertmanager.yml)

### Lancement de la stack

```bash
docker compose up -d
docker compose ps
```

---

## Vérification des targets dans Prometheus

Dans Prometheus, **Status → Target health**, vérification que tous les jobs (`pve`, `node`, `prometheus`, `cadvisor`) sont bien à l'état **UP**.

![Target health Prometheus](./pictures/9.status-prometheus.png)

---

## Connexion de Grafana à Prometheus

### Première connexion à Grafana

Accès via `http://IP_DU_PC:3000`, login par défaut : `admin` / `admin`. Un changement de mot de passe est demandé dès la première connexion.

![Login Grafana](./pictures/10.mdps-grafana.png)

### Ajout de la source de données Prometheus

Dans **Connections → Data sources → Add data source → Prometheus**, l'URL renseignée est celle du conteneur Prometheus sur le réseau Docker interne :

```
http://prometheus:9090
```

Puis **Save & test** pour valider la connexion.

![Data source Prometheus dans Grafana](./pictures/11.source-prometheus.png)

---

## Importation des dashboards Grafana recommandés

Dans Grafana (**Dashboards → New → Import**), utiliser les identifiants suivants pour importer rapidement des vues complètes :

- **Proxmox VE** (via pve-exporter) : `ID 10347`
- **Hôtes Linux** (Node Exporter Full) : `ID 1860`
- **Docker & Conteneurs** (cAdvisor) : `ID 14282`

![Dashboard Proxmox via Prometheus](./pictures/12.import-dashboard.png)

---

## Alertmanager — alertes automatiques

### Règles d'alerte

Définies dans [alert_rule.yml](./prometheus/alert_rule.yml) — seuils CPU/RAM/disque, détection de service down, etc.

### Routage des notifications

Défini dans [alertmanager.yml](./alertmanager.yml) — regroupement des alertes et envoi par e-mail via le relais Discord configuré.