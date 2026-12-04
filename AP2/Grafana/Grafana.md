# Grafana - tableau de bord de l'infrastructure

| | |
| --- | --- |
| **Atelier** | AP 2, chantier 2 |
| **Objectif** | Afficher l'état de l'infrastructure dans un tableau de bord, à partir des données collectées par Zabbix |
| **Prérequis** | [Zabbix](../Zabbix/Zabbix.md) installé et supervisant les serveurs |
| **État** | **Réalisé** : tableau de bord « Infrastructure redone.local » |
| **Accès** | `http://srv-zabbix.redone.local:3000`, compte `admin` / `admin` (voir [Identifiants](../../Identifiants.md)) |

## Plan

| # | Étape | État |
| --- | --- | --- |
| 1 | Installer Grafana et le plugin Zabbix sur `SRV-ZABBIX` | Réalisé |
| 2 | Ouvrir le port 3000 dans le pare-feu | Réalisé |
| 3 | Relier Grafana à l'API de Zabbix | Réalisé |
| 4 | Tableau de bord | Réalisé |

## 1. Valeurs retenues

| Paramètre | Valeur |
| --- | --- |
| Serveur | `SRV-ZABBIX` (10.2.81.8), à côté de Zabbix |
| Grafana | 13.3.2, dépôt officiel `rpm.grafana.com` |
| Plugin | Zabbix pour Grafana (`alexanderzobnin-zabbix-app`) 6.12.0 |
| Port | 3000 |
| Source de données | API Zabbix `http://127.0.0.1/api_jsonrpc.php`, compte `Admin` |

Grafana est installé **sur le serveur de supervision** : il interroge Zabbix en local, sans réseau ni pare-feu entre les deux. Zabbix collecte les données et déclenche les alertes ; Grafana les met en forme.

## 2. Installer Grafana et le plugin Zabbix

Depuis `SRV-GLPI`, en SSH sur `SRV-ZABBIX` (`ssh root@10.2.81.8`) :

```
cat > /etc/yum.repos.d/grafana.repo <<'EOF'
[grafana]
name=grafana
baseurl=https://rpm.grafana.com
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://rpm.grafana.com/gpg.key
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
EOF
dnf install -y grafana
grafana cli --homepath /usr/share/grafana --config /etc/grafana/grafana.ini plugins install alexanderzobnin-zabbix-app
chown -R grafana:grafana /var/lib/grafana/plugins
systemctl enable --now grafana-server
```

Le dépôt officiel de Grafana fournit la dernière version signée. Le plugin Zabbix est téléchargé dans `/var/lib/grafana/plugins`, puis Grafana est démarré et activé au démarrage.

![Plugin Zabbix installé](images/01-installation-plugin.png)

## 3. Ouvrir le port 3000

L'appliance Zabbix filtre les connexions avec **iptables** : seuls SSH, l'agent Zabbix, le web (80, 443) et SNMP sont autorisés, puis une règle `DROP` bloque toute nouvelle connexion TCP. Une règle est ajoutée pour Grafana **juste avant** ce blocage, puis enregistrée pour survivre au redémarrage :

```
iptables -I INPUT 10 -p tcp --dport 3000 -j ACCEPT -m comment --comment "Grafana"
iptables-save > /etc/sysconfig/iptables
```

Les règles sont lues dans l'ordre : placée avant le `DROP`, la règle Grafana s'applique en premier.

![Règle iptables pour Grafana](images/02-pare-feu.png)

## 4. Relier Grafana à Zabbix

Le plugin comprend deux parties : l'**application** Zabbix (tableaux de bord prêts à l'emploi), activée dans *Administration > Plugins*, et la **source de données** Zabbix.

![Plugin Zabbix dans Grafana](images/03-plugins.png)

*Connections > Data sources > Add new data source > Zabbix* :

| Champ | Valeur | Pourquoi |
| --- | --- | --- |
| URL | `http://127.0.0.1/api_jsonrpc.php` | API de Zabbix, en local ; `127.0.0.1` plutôt que `localhost`, qui serait résolu en IPv6 |
| Authentication method | No Authentication | Le serveur web de Zabbix n'est pas protégé par un mot de passe HTTP |
| Zabbix Connection | `Admin` / `zabbix` | Compte de l'interface Zabbix, utilisé par Grafana pour lire les données |

![Connexion à l'API Zabbix](images/04-connexion-zabbix.png)

Le test réussit : Grafana dialogue avec l'**API Zabbix 7.4.16**.

![Test de la source de données](images/05-test-source.png)

## 5. Tableau de bord

*Connections > Data sources > Build a dashboard*, puis un panneau par information. Le tableau de bord s'appelle **Infrastructure redone.local**.

| Panneau | Requête Zabbix | Visualisation |
| --- | --- | --- |
| CPU - serveurs Windows | *Metrics* : groupe `Windows Servers`, hôtes `/.*/`, tag `component: cpu`, élément `CPU utilization` | Courbes (*Time series*) |
| Mémoire - serveurs Windows | *Metrics* : groupe `Windows Servers`, hôtes `/.*/`, tag `component: memory`, élément `Memory utilization` | Courbes (*Time series*) |
| Problèmes en cours | *Problems* : groupes et hôtes `/.*/` | Tableau des problèmes |

L'hôte `/.*/` est une expression régulière qui sélectionne **tous les hôtes du groupe** : un serveur ajouté plus tard au groupe apparaît automatiquement, sans modifier le panneau.

Chaque panneau de métriques affiche une courbe par serveur. Les mesures commencent vers 11h30, à l'installation des agents.

![Panneau CPU en cours de configuration](images/06-panneau-cpu.png)

Le tableau de bord réunit la charge processeur et mémoire des trois serveurs Windows et la liste des problèmes en cours, avec leur sévérité.

![Tableau de bord Infrastructure redone.local](images/07-tableau-de-bord.png)

Le panneau des problèmes remonte des points réels à traiter : la mémoire de `DC02` proche de la saturation (*High swap space usage*), un espace disque faible sur la racine du serveur Zabbix et deux services de mise à jour arrêtés sur `SRV-VEEAM`. C'est l'intérêt de la supervision : ces points n'avaient été signalés par personne.

## Questions pour l'oral

- **Pourquoi Grafana en plus de Zabbix ?** Zabbix collecte et alerte ; Grafana met en forme des tableaux de bord plus lisibles et personnalisables, utiles pour présenter l'état de l'infrastructure.
- **Comment Grafana obtient-il les données ?** Par l'**API JSON-RPC** de Zabbix (`api_jsonrpc.php`), avec un compte Zabbix ; Grafana ne stocke pas les mesures, il les lit à la demande.
- **Pourquoi la page Grafana restait-elle bloquée ?** Le pare-feu iptables de l'appliance rejetait le port 3000 : il a fallu ajouter une règle avant la règle de blocage.
- **Que signifie `/.*/` dans le champ Host ?** Une expression régulière qui correspond à tous les noms : le panneau suit automatiquement les serveurs ajoutés au groupe.
- **Que montre le tableau de bord sur DC02 ?** Sa mémoire est presque saturée : la supervision révèle un besoin (ajouter de la mémoire à la VM) avant qu'un utilisateur ne constate des lenteurs.
- **Pourquoi `127.0.0.1` et pas `localhost` ?** `localhost` peut être résolu en IPv6 (`::1`), alors que le serveur web n'écoute qu'en IPv4.
