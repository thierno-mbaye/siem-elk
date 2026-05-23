# 🛡️ Déploiement d'un SIEM open-source — Stack ELK

> Plateforme de supervision de sécurité couvrant Linux et Windows — collecte de logs, détection d'incidents et visualisation en temps réel.

**Auteur :** Thierno Mbaye — Mastère Expert IT — Cybersécurité & Réseaux — École IRIS Paris  
**Stack :** Elasticsearch · Logstash · Kibana · Filebeat · Winlogbeat · Docker  
**Portfolio :** [thierno-mbaye.github.io](https://thierno-mbaye.github.io)

---

## 📋 Table des matières

1. [Présentation du projet](#1-présentation-du-projet)
2. [Architecture](#2-architecture)
3. [Déploiement de la stack ELK](#3-déploiement-de-la-stack-elk)
4. [Collecte des logs Linux — Filebeat](#4-collecte-des-logs-linux--filebeat)
5. [Collecte des logs Windows — Winlogbeat](#5-collecte-des-logs-windows--winlogbeat)
6. [Visualisation dans Kibana](#6-visualisation-dans-kibana)
7. [Règles de détection](#7-règles-de-détection)
8. [Dashboard SIEM](#8-dashboard-siem)
9. [Conclusion](#9-conclusion)

---

## 1. Présentation du projet

Un SIEM (Security Information and Event Management) est le cœur d'un SOC. Il permet de **collecter**, **centraliser**, **analyser** et **visualiser** les événements de sécurité issus de sources hétérogènes — serveurs Linux, postes Windows, applications, équipements réseau.

Ce projet implémente un SIEM complet à partir de briques open-source de la stack ELK, déployé via Docker Compose sur un environnement Linux.

### Objectifs
- Collecter les logs de sécurité depuis une machine **Linux (Kali)** et une machine **Windows**
- Centraliser et indexer ces logs dans **Elasticsearch**
- Créer **3 règles de détection** couvrant les attaques les plus courantes
- Simuler des attaques réelles pour valider les alertes
- Construire un **dashboard Kibana** de supervision

---

## 2. Architecture

```
┌─────────────────┐         ┌─────────────────────────────────────┐
│   Kali Linux    │         │         Ubuntu (Serveur ELK)         │
│  172.20.10.11   │         │           172.20.10.14               │
│                 │         │                                      │
│  [Filebeat] ────┼────────►│ [Logstash:5044] ──► [Elasticsearch] │
└─────────────────┘         │                          │           │
                            │ [Logstash:5045] ──► [Elasticsearch] │
┌─────────────────┐         │                          │           │
│    Windows      │         │                     [Kibana:5601]    │
│  172.20.10.10   │         │                          │           │
│                 │         └──────────────────────────┼───────────┘
│ [Winlogbeat] ───┼────────────────────────────────────►
└─────────────────┘
```

### Stack technique

| Composant | Version | Rôle |
|-----------|---------|------|
| Elasticsearch | 7.17.9 | Stockage et indexation des logs |
| Logstash | 7.17.9 | Pipeline de traitement et enrichissement |
| Kibana | 7.17.9 | Visualisation et dashboards |
| Filebeat | 7.17.9 | Agent de collecte Linux |
| Winlogbeat | 7.17.9 | Agent de collecte Windows |
| Docker Compose | v2 | Déploiement conteneurisé |

---

## 3. Déploiement de la stack ELK

La stack ELK est déployée sur Ubuntu via Docker Compose.

### Prérequis

```bash
sudo sysctl -w vm.max_map_count=262144
mkdir ~/siem-elk && cd ~/siem-elk
mkdir -p logstash/pipeline
```

### Démarrage

```bash
docker compose up -d
docker compose ps
```

![Conteneurs ELK UP](screenshots/01-elk-containers-up.png)
*Les 3 conteneurs Elasticsearch, Logstash et Kibana démarrés*

### Vérification d'Elasticsearch

```bash
curl http://localhost:9200
```

![Elasticsearch UP](screenshots/01-elasticsearch-up.png)
*Elasticsearch répond correctement sur le port 9200*

### Interface Kibana

![Kibana Welcome](screenshots/02-kibana-welcome.png)
*Interface d'accueil de Kibana accessible sur http://localhost:5601*

---

## 4. Collecte des logs Linux — Filebeat

Filebeat est installé sur **Kali Linux (172.20.10.11)** et envoie ses logs vers Logstash sur Ubuntu.

### Installation et configuration

```bash
curl --http1.1 -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.17.9-amd64.deb
sudo dpkg -i filebeat-7.17.9-amd64.deb
```

Configuration de `filebeat.yml` :

```yaml
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/dpkg.log
    - /var/log/boot.log
  tags: ["linux", "kali"]

output.logstash:
  hosts: ["172.20.10.14:5044"]
```

### Réception des logs dans Logstash

```bash
docker logs logstash --tail 10
```

![Logstash reçoit les logs](screenshots/03-logstash-receiving-logs.png)
*Logstash reçoit les connexions de Filebeat sur le port 5044*

### Index créé dans Elasticsearch

```bash
curl http://localhost:9200/_cat/indices?v
```

![Index Elasticsearch Linux](screenshots/04-elasticsearch-log....png)
*Index siem-logs-linux créé avec 210 documents*

---

## 5. Collecte des logs Windows — Winlogbeat

Winlogbeat est installé sur **Windows (172.20.10.10)** et collecte les Event Logs de sécurité.

### Configuration — winlogbeat.yml

```yaml
winlogbeat.event_logs:
  - name: Security
    event_id: 4624, 4625, 4720, 4726, 4732
  - name: System
  - name: Application

output.logstash:
  hosts: ["172.20.10.14:5045"]
```

Les Event IDs surveillés :
- **4624** → Connexion réussie
- **4625** → Échec de connexion
- **4720** → Création de compte utilisateur

### Index Windows dans Elasticsearch

![Index Elasticsearch Windows](screenshots/07-elasticsearch-win...png)
*Dizaines d'index siem-logs-windows avec des milliers de documents*

---

## 6. Visualisation dans Kibana

### Index Pattern

Dans Kibana → Stack Management → Index Patterns → `siem-logs-*`

![Index Pattern Kibana](screenshots/06-kibana-index-pattern.png)
*Index pattern couvrant 63 sources Linux et Windows*

### Discover — Logs Linux et Windows réunis

![Discover Kibana](screenshots/05-kibana-discover-logs.png)
*210 logs Linux visibles dans Kibana*

![Discover Linux et Windows](screenshots/08-kibana-discover-linux...s.png)
*1348 logs Linux et Windows visibles dans Kibana en temps réel*

---

## 7. Règles de détection

Les 3 règles sont implémentées sous forme de recherches KQL dans Discover et sauvegardées dans la bibliothèque Kibana.

---

### Règle 1 — Connexions réussies Windows (Event ID 4624)

**Requête KQL :**
```
event.code: 4624
```

**Description :** Détecte toutes les connexions réussies sur le système Windows. Permet de construire une baseline et de détecter des connexions à des horaires inhabituels.

![Règle 1](screenshots/09-regle1-connexions-reussies.png)
*199 connexions réussies détectées (Event ID 4624)*

---

### Règle 2 — Tentatives de connexion échouées — Bruteforce (Event ID 4625)

**Requête KQL :**
```
event.code: 4625
```

**Description :** Détecte les échecs d'authentification. Un nombre élevé en peu de temps est caractéristique d'une attaque bruteforce.

**Simulation de l'attaque :**
```powershell
$credential = New-Object System.Management.Automation.PSCredential("fakeuser", 
  (ConvertTo-SecureString "wrongpassword" -AsPlainText -Force))
Start-Process notepad -Credential $credential
```
*Répété 5 fois pour simuler un bruteforce*

![Règle 2](screenshots/10-regle2-connexions-echo...s.png)
*6 tentatives d'authentification échouées détectées en temps réel (Event ID 4625)*

---

### Règle 3 — Création de compte utilisateur (Event ID 4720)

**Requête KQL :**
```
event.code: 4720
```

**Description :** Détecte la création d'un nouveau compte utilisateur Windows. Un attaquant crée souvent un compte backdoor pour maintenir son accès après une compromission.

**Simulation :**
```powershell
New-LocalUser -Name "testuser" -Password (ConvertTo-SecureString "Test@1234" -AsPlainText -Force)
```

![Règle 3](screenshots/11-regle3-creation-compte.png)
*Création du compte "testuser" détectée immédiatement (Event ID 4720)*

---

## 8. Dashboard SIEM

Le dashboard regroupe les 3 règles et le graphique des événements sur une seule page.

![Dashboard SIEM](screenshots/12-dashboard-visua....png)
*Dashboard SIEM complet avec les 3 règles et le graphique des événements de sécurité*

### Contenu du dashboard

| Panel | Type | Description |
|-------|------|-------------|
| Règle 1 — Connexions réussies (4624) | Metric | Compteur de connexions réussies |
| Règle 2 — Connexions échouées (4625) | Metric | Compteur de tentatives échouées |
| Règle 3 — Création de compte (4720) | Metric | Compteur de créations de comptes |
| Événements de sécurité | Bar chart | Vue globale des 3 event codes |
| Logs création de compte | Table | Détail des événements 4720 |

---

## 9. Conclusion

Ce projet implémente un SIEM open-source complet couvrant :

✅ **Collecte multi-sources** — Linux (Filebeat) et Windows (Winlogbeat)  
✅ **Centralisation** — Logstash reçoit et enrichit les logs avant indexation  
✅ **Stockage** — Elasticsearch indexe les événements par OS et par date  
✅ **3 règles de détection** — connexions réussies, bruteforce, création de compte  
✅ **Simulation d'attaques réelles** — bruteforce PowerShell, création de compte backdoor  
✅ **Dashboard** — visualisation unifiée pour analyste SOC  

Ce type de plateforme est utilisé dans les SOC pour la détection et la réponse aux incidents. La stack ELK est l'une des solutions open-source les plus répandues en entreprise.

---

## 🚀 Démarrage rapide

```bash
git clone https://github.com/thierno-mbaye/siem-elk
cd siem-elk
sudo sysctl -w vm.max_map_count=262144
docker compose up -d
```

Accéder à Kibana sur `http://localhost:5601`

---

**👨‍💻 Thierno Mbaye**  
[Portfolio](https://thierno-mbaye.github.io) · [LinkedIn](https://linkedin.com/in/thierno-mbaye) · [GitHub](https://github.com/thierno-mbaye)
