# HomeLab Monitoring

Dashboard centralisé pour surveiller en temps réel l'état de toute mon infrastructure (serveurs physiques, VM/LXC, services) sans avoir à se connecter en SSH sur chaque machine pour vérifier que tout va bien.

## Contexte

Mon infra tourne sur plusieurs machines physiques différentes (Dell, HP, PC gamer) réparties entre un cluster Proxmox et des serveurs standalone, le tout segmenté en VLAN via pfSense. Le but de ce projet est simple : avoir une vue unique, en temps réel, de la santé de tout ce petit monde (CPU, RAM, disque, réseau, disponibilité des services), avec des alertes automatiques en cas de problème.

## Stack utilisée

- **Prometheus** — collecte et stockage des métriques
- **Grafana** — visualisation / dashboards
- **pve-exporter** — export des métriques Proxmox (CPU, RAM, VM, LXC...)
- **Docker / Docker Compose** — pour faire tourner tout ça proprement dans un seul conteneur LXC

## Infra concernée

- Cluster Proxmox (3 nœuds) : Dell PowerEdge R340, HP ProLiant DL360 G7, PC gamer (RTX 3060)
- TrueNAS (HP ProLiant DL380p G8)
- Serveur web (Dell PowerEdge R710)
- pfSense (routage / VLAN 10 admin - VLAN 20 serveurs)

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

## Étape de création pour le LXC et le dev

### 1. Téléchargement du template CT
 
Dans **Storage 'local' → CT Templates**, faut cliquer sur **Templates** et télécharger le template `debian-12-standard_12.12-1_amd64.tar.zst` pour créer le conteneur LXC 104 (Monitoring).
 
![Template CT Debian 12](./pictures/6.lxc-templates.png)

### 2. Création du conteneur LXC dédié

Créé un conteneur LXC pour héberger toute la stack de monitoring, avec la configuration suivante :

- **Template** : Debian 12
- **Hostname** : Monitoring
- **CT ID** : 104
- **Unprivileged container** : activé (sécurité)
- **Nesting** : activé (nécessaire pour faire tourner Docker à l'intérieur du LXC)
- **CPU** : 2 cores
- **RAM** : 2048 Mo
- **Réseau** : DHCP

![Création du LXC](./pictures/8.lxc-details.png)
 
## 3. Préparation du LXC
 
### Mettre à jour & installation des paquets de base
 
```bash
apt update && apt upgrade -y
apt install -y curl ca-certificates gnupg nano sudo
```
 
### Installer Docker
 
```bash
curl -fsSL https://get.docker.com | sh
apt install -y docker-compose-plugin
```
 
### Création du dossier de travail
 
```bash
mkdir -p /opt/monitoring/prometheus
cd /opt/monitoring/
```
 
### Fichier de config pour l'exporter Proxmox
 
```bash
nano pve.yml
```
 
Contenu du fichier : [pve.yml](./pve.yml)
 
### Fichier de config Prometheus
 
```bash
nano prometheus/prometheus.yml
```
 
Contenu du fichier : [prometheus.yml](./prometheus/prometheus.yml)
 
### Fichier docker-compose.yml
 
```bash
nano docker-compose.yml
```
 
Contenu du fichier : [docker-compose.yml](./docker-compose.yml)

## 4. Installation de node_exporter
 
### Utilité
 
`pve-exporter` donne uniquement des métriques côté **Proxmox** (CPU/RAM/disque vus par l'hyperviseur, état des VM/LXC, infos du cluster). Il ne donne pas le détail réel de ce qui se passe **au niveau du système d'exploitation** de la machine elle-même (usage disque par partition, charge système, trafic réseau détaillé, mémoire cache/buffers, etc.).
 
`node_exporter` est l'exporter standard de l'écosystème Prometheus pour ce genre de métriques. Il tourne directement sur la machine à surveiller (ici sur chaque nœud du cluster Proxmox) et expose ses métriques sur le port `9100`, que Prometheus vient ensuite scraper.
 
### Téléchargement et installation du binaire
 
À exécuter directement sur la machine à monitorer (ex : `pve2`) :
 
```bash
cd /tmp
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvf node_exporter-1.8.2.linux-amd64.tar.gz
mv node_exporter-1.8.2.linux-amd64/node_exporter /usr/local/bin/
rm -rf node_exporter-1.8.2.linux-amd64*
```
 
### Création d'un utilisateur dédié
 
Pas besoin de faire tourner `node_exporter` en root, on lui crée un utilisateur système dédié, sans shell :
 
```bash
useradd --no-create-home --shell /usr/sbin/nologin node_exporter
```
 
### Création du service systemd
 
```bash
nano /etc/systemd/system/node_exporter.service
```
 
Contenu du fichier : [node_exporter.service](./node_exporter.service)
 
### Activation et démarrage du service
 
```bash
systemctl daemon-reload
systemctl enable --now node_exporter
systemctl status node_exporter
```
  
### Vérification
 
Depuis la machine elle-même :
 
```bash
curl http://localhost:9100/metrics
```

### Lancement de la stack

Depuis le LXC :
 
```bash
docker compose up --build -d
```
 
### Vérification
 
```bash
docker ps -a
```
 
## 5. Vérification des targets dans Prometheus
 
Dans Prometheus, **Status → Target health**, vérification que tous les jobs (`pve`, `node`, `prometheus`) sont bien à l'état **UP**.
 
![Target health Prometheus](./pictures/9.status-prometheus.png)
 
## 6. Connexion de Grafana à Prometheus
 
### Première connexion à Grafana
 
Accès via `http://IP_DU_LXC:3000`, login par défaut : `admin` / `admin`. Un changement de mot de passe est demandé dès la première connexion.
 
![Login Grafana](./pictures/10.mdps-grafana.png)
 
### Ajout de la source de données Prometheus
 
Dans **Connections → Data sources → Add data source → Prometheus**, l'URL renseignée est celle du conteneur Prometheus sur le réseau Docker interne :
 
```
http://prometheus:9090
```
 
Puis **Save & test** pour valider la connexion.
 
![Data source Prometheus dans Grafana](./pictures/11.source-prometheus.png)
 
## 7. Import des dashboards
 
### Dashboard Proxmox
 
Dans **Dashboards → New → Import**, import via l'ID `10347` (dashboard communautaire "Proxmox via Prometheus"), sélection de la source de données Prometheus créée juste avant, puis **Import**.
 
![Dashboard Proxmox via Prometheus](./pictures/12.import-dashboard.png)