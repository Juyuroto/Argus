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