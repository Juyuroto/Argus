# HomeLab Monitoring

Dashboard centralisé pour surveiller en temps réel l'état de toute mon infrastructure (serveurs physiques, VM/LXC, services) sans avoir à se connecter en SSH sur chaque machine pour vérifier que tout va bien.

## Contexte

Mon infra tourne sur plusieurs machines physiques différentes (Dell, HP, PC gamer) réparties entre un cluster Proxmox et des serveurs standalone, le tout segmenté en VLAN via pfSense. Le but de ce projet est simple : avoir une vue unique, en temps réel, de la santé de tout ce petit monde (CPU, RAM, disque, réseau, disponibilité des services), avec des alertes automatiques en cas de problème.

## Stack utilisée

- **Prometheus** — Collecte et stockage chronologique des métriques
- **Grafana** — Visualisation et graphiques / dashboards
- **Alertmanager** — Gestion, regroupement et routage des alertes (envoi d'e-mails)
- **pve-exporter** — Exportateur dédié à l'API Proxmox VE (état du cluster, nœuds, stockage, VMs/LXCs)
- **node-exporter** — Métriques système bas niveau (OS Linux, hôtes Proxmox, pfSense, PC local)
- **cAdvisor** — Analyse des performances et de la consommation des conteneurs Docker
- **Docker / Docker Compose** — Orchestration globale de la stack de monitoring

## Infra concernée

- **pfSense** (routage / VLAN 10 admin - VLAN 20 serveurs)
- **VLAN 20 (Compute / Hyperviseurs) :**
  - **Cluster Proxmox (4 nœuds) :** DELL PowerEdge R340, DELL PowerEdge R710, HP ProLiant DL360 G7, Acer Predator Orion 3000
  - **Hôte autonome :** HP ProLiant DL380p G8
- **VLAN 10 (Management & Administration) :**
  - **Monitoring PC :** Machine locale hébergeant la stack Docker de surveillance
  - **pfSense :** Pare-feu / Routeur principal
  - **PC Admin**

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
            | SMTP (Port 8025)         |           |                     | Docker Socket
            v                          |           |                     v
    +---------------+                  |           |             +---------------+
    | Serveur Mail  |                  |           |             |  Conteneurs   |
    | (Notifications)                  |           |             | Docker Locaux |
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
                        |  - 5x Serveurs                           |
                        |  - Toutes les VMs                        |
                        |  - Routeur pfSense                       |
                        |  - PC Monitoring                         |
                        +------------------------------------------+
```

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

## Préparation PC Monitoring

### 1.L'ISO de Debian 12

[Télécharger la version Netinst](https://www.debian.org/distrib/netinst)

Suivre les démarches d'installation

### 2.Installation

#### 1.Mettre à jour le système et installer les outils de base

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git nano htop net-tools ca-certificates gnupg sudo
```

#### 2.Installer Docker Engine & Docker Compose

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker $USER
newgrp docker
```

#### 3.Installer node-exporter

```bash
sudo apt install -y prometheus-node-exporter
```

#### 4.Activer et vérifier les services

```bash
# Activer le démarrage automatique
sudo systemctl enable --now docker
sudo systemctl enable --now prometheus-node-exporter

# Vérifier l'état des services
sudo systemctl status docker
sudo systemctl status prometheus-node-exporter
```

### 3.Arborescence du projet

Sur le PC hébergeant Docker, l'arborescence des fichiers de configuration est la suivante :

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

### 4.Lancement de la stack
 
Déployer l'ensemble des services en arrière-plan :
 
```bash
docker compose up -d
```

Vérifier l'état de fonctionnement des conteneurs :

```bash
docker compose ps
```
 
## 5.Vérification des targets dans Prometheus
 
Dans Prometheus, **Status → Target health**, vérification que tous les jobs (`pve`, `node`, `prometheus`) sont bien à l'état **UP**.
 
![Target health Prometheus](./pictures/9.status-prometheus.png)
 
## 6. Connexion de Grafana à Prometheus
 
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
 
## 7. Importation des Dashboards Grafana recommandés

Dans Grafana (**Dashboards → New → Import**), utiliser les identifiants suivants pour importer rapidement des vues complètes :

- **Proxmox VE** (via pve-exporter) : `ID 10347`

- **Hôtes Linux** (Node Exporter Full) : `ID 1860`

- **Docker & Conteneurs** (cAdvisor) : `ID 14282`
 
![Dashboard Proxmox via Prometheus](./pictures/12.import-dashboard.png)