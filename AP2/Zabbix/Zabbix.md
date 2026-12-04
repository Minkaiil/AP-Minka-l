# Zabbix - supervision des serveurs

| | |
| --- | --- |
| **Atelier** | AP 2, chantier 1 |
| **Objectif** | Superviser les serveurs de l'infrastructure et être alerté dès qu'un incident survient |
| **Prérequis** | [Active Directory et DNS](../../Infrastructure/Active-Directory/Active-Directory.md) |
| **État** | **Réalisé** : trois serveurs supervisés, alerte testée |
| **Accès** | `http://srv-zabbix.redone.local`, compte `Admin` / `zabbix` (voir [Identifiants](../../Identifiants.md)) |

## Plan

| # | Étape | État |
| --- | --- | --- |
| 1 | Créer la VM `SRV-ZABBIX` | Réalisé |
| 2 | Installer l'appliance Zabbix | Réalisé |
| 3 | Réseau, nom et DNS | Réalisé |
| 4 | Initialiser la base de données | Réalisé |
| 5 | Première connexion à l'interface web | Réalisé |
| 6 | Agents Zabbix sur DC01, DC02 et SRV-VEEAM | Réalisé |
| 7 | Test d'une alerte | Réalisé |

## 1. Valeurs retenues

| Paramètre | Valeur |
| --- | --- |
| Nom de la VM (Proxmox) | `SRV-ZABBIX`, VMID 607, pool `Minkail` |
| Système | Zabbix Appliance (Rocky Linux 8.10), installée par le réseau |
| Zabbix | 7.4.16 : serveur, interface web, base MySQL |
| Agents | Zabbix agent 2 (7.4) sur `DC01`, `DC02`, `SRV-VEEAM` |
| Processeur, mémoire | 2 sockets × 2 cœurs (4 vCPU), 4 Gio |
| Disque | 32 Gio sur `Raid5-VMs` |
| Réseau | pont `vmbr2`, **VLAN 600**, VirtIO |
| Nom | `srv-zabbix.redone.local` |
| Adresse IP | 10.2.81.8/24, passerelle 10.2.81.1 |
| DNS | 10.2.81.2 (`DC01`), puis 10.2.81.3 (`DC02`) |

## 2. Créer la machine virtuelle

L'**appliance Zabbix** est une image officielle qui installe en une fois le système, le serveur Zabbix, l'interface web et la base de données, déjà configurés ensemble. Le gain de temps est consacré à la supervision elle-même.

![Récapitulatif de la VM](images/01-vm-confirmation.png)

## 3. Installer l'appliance

Au démarrage sur l'ISO `zabbix_appliance-7.4.14-netinstall.iso`, l'installation est **entièrement automatique** : un fichier de réponses (*kickstart*) partitionne le disque et installe Rocky Linux et Zabbix, en téléchargeant les paquets les plus récents (d'où la version 7.4.16).

![Installation automatique](images/02-installation-automatique.png)

Après le redémarrage, la connexion en `root` sur la console rappelle les identifiants de l'interface web. La carte `eth0` a reçu une adresse provisoire du DHCP de la salle.

![Première connexion](images/03-premiere-connexion.png)

## 4. Réseau, nom et DNS

L'appliance configure le réseau par un **fichier texte par carte**, `/etc/sysconfig/network-scripts/ifcfg-eth0`. Passer en adresse fixe revient à réécrire ce fichier. La console de l'appliance n'ayant pas de presse-papiers, l'administration se fait en **SSH depuis `SRV-GLPI`** (`ssh root@10.2.81.18`, puis `ssh root@10.2.81.8`).

```
cat > /etc/sysconfig/network-scripts/ifcfg-eth0 <<'EOF'
DEVICE=eth0
TYPE=Ethernet
ONBOOT=yes
BOOTPROTO=none
IPADDR=10.2.81.8
PREFIX=24
GATEWAY=10.2.81.1
DNS1=10.2.81.2
DNS2=10.2.81.3
DOMAIN=redone.local
EOF
hostnamectl set-hostname srv-zabbix.redone.local
systemctl restart network
```

| Ligne | Rôle |
| --- | --- |
| `BOOTPROTO=none` | Adresse fixe, plus de DHCP |
| `IPADDR`, `PREFIX`, `GATEWAY` | 10.2.81.8/24, passerelle 10.2.81.1 |
| `DNS1`, `DNS2`, `DOMAIN` | Les deux contrôleurs de domaine et le suffixe `redone.local` |
| `ONBOOT=yes` | La carte s'active au démarrage |

![Réseau du serveur](images/04-reseau.png)

Sur `DC01`, enregistrement **A** `srv-zabbix` → `10.2.81.8` avec son **PTR**.

![Enregistrement DNS](images/05-dns.png)

Le nom donne l'adresse et l'adresse donne le nom.

![Résolution directe et inverse](images/06-resolution.png)

## 5. Initialiser la base de données

À la première ouverture, l'interface web affichait une erreur de base de données. Le script de premier démarrage de l'appliance ne s'était pas terminé : les fichiers de configuration contenaient encore des valeurs provisoires (`replace_user`, `replace_password`) et la base ne comptait que 12 tables au lieu de 207.

![Diagnostic : configuration provisoire et base incomplète](images/07-base-diagnostic.png)

La base est recréée et le schéma officiel importé, puis les deux comptes de la base reçoivent un mot de passe, reporté dans la configuration du serveur et de l'interface :

```
set +H
systemctl stop zabbix-server
mysql -e "DROP DATABASE zabbix; CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;"
mysql -e "ALTER USER 'zabbix_srv'@'localhost' IDENTIFIED BY 'Minka2026!'; ALTER USER 'zabbix_web'@'localhost' IDENTIFIED BY 'Minka2026!';"
mysql -e "GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix_srv'@'localhost'; GRANT SELECT, INSERT, UPDATE, DELETE ON zabbix.* TO 'zabbix_web'@'localhost'; FLUSH PRIVILEGES;"
mysql -e "SET GLOBAL log_bin_trust_function_creators = 1;"
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 zabbix
mysql -e "SET GLOBAL log_bin_trust_function_creators = 0;"
sed -i 's/^DBUser=.*/DBUser=zabbix_srv/' /etc/zabbix/zabbix_server.conf
echo 'DBPassword=Minka2026!' >> /etc/zabbix/zabbix_server.conf
sed -i "s/replace_user/zabbix_web/; s/replace_password/Minka2026!/; s/replace_name/SRV-ZABBIX/" /etc/zabbix/web/zabbix.conf.php
systemctl start zabbix-server
```

| Élément | Rôle |
| --- | --- |
| `set +H` | Désactive le rappel d'historique de bash, qui interprète le `!` du mot de passe |
| `utf8mb4_bin` | Encodage et tri exigés par Zabbix |
| `zabbix_srv`, `zabbix_web` | Un compte par composant : le serveur a tous les droits sur la base, l'interface seulement la lecture et l'écriture des données (**moindre privilège**) |
| `server.sql.gz` | Schéma et données initiales, de la même version que le serveur (7.4.16) |
| `log_bin_trust_function_creators` | Autorise temporairement la création des déclencheurs de la base pendant l'import |

La base compte **207 tables**, le serveur est actif et commence déjà à se superviser lui-même.

![Base importée et serveur démarré](images/08-base-importee.png)

## 6. Interface web

`http://srv-zabbix.redone.local`, compte `Admin` / `zabbix`. Le tableau de bord confirme que le serveur fonctionne (*Zabbix server is running : Yes*), en version 7.4.16 pour le serveur et l'interface.

![Tableau de bord](images/09-tableau-de-bord.png)

Le mot de passe par défaut est conservé pour faciliter l'accès des correcteurs au laboratoire. En entreprise, il serait changé dès la première connexion.

## 7. Agents sur les serveurs

Un **agent** est un service installé sur chaque serveur : il mesure le processeur, la mémoire, les disques et les services, et répond au serveur Zabbix sur le **port 10050**.

| Machine | Adresse | Pourquoi la superviser |
| --- | --- | --- |
| `DC01` | 10.2.81.2 | Annuaire et DNS principal |
| `DC02` | 10.2.81.3 | Second contrôleur : il prend le relais si `DC01` tombe |
| `SRV-VEEAM` | 10.2.81.7 | Sauvegardes : l'espace libre du disque `V:` est surveillé |

Sur chaque machine, l'agent **Zabbix agent 2** (Windows, 7.4, MSI) est téléchargé depuis `zabbix.com/download_agents` et installé avec :

| Champ | Valeur |
| --- | --- |
| Host name | nom de la machine (`DC01`, `DC02`, `SRV-VEEAM`) |
| Zabbix server, active checks | `10.2.81.8` |
| Port | `10050` |

Le pare-feu de Windows n'accepte le port 10050 que depuis le serveur Zabbix :

```
New-NetFirewallRule -DisplayName "Zabbix Agent" -Direction Inbound -Protocol TCP -LocalPort 10050 -RemoteAddress 10.2.81.8 -Action Allow
```

Dans Zabbix, chaque machine est déclarée comme hôte (*Data collection > Hosts > Create host*) avec le même nom que dans l'agent, le modèle **Windows by Zabbix agent**, le groupe **Windows Servers** et une interface agent sur son adresse.

![Déclaration de DC01](images/10-hote-dc01.png)

Les trois serveurs sont joignables (**ZBX** en vert). Le modèle crée automatiquement une centaine d'éléments mesurés et de déclencheurs par serveur Windows : processeur, mémoire, espace disque, services en démarrage automatique. L'hôte *Zabbix server* est l'appliance elle-même, supervisée par son agent local (127.0.0.1).

![Hôtes supervisés](images/11-hotes.png)

Les postes de travail (`CLIENT01`, poste Debian) ne sont pas supervisés : on surveille les serveurs dont dépendent les utilisateurs.

## 8. Test d'une alerte

Scénario : le service DNS d'un contrôleur de domaine s'arrête. Le test est fait sur `DC02` : `DC01` continue de répondre aux requêtes DNS pendant ce temps.

```
Stop-Service DNS
```

Moins d'une minute plus tard, Zabbix affiche le problème dans *Monitoring > Problems* : **« "DNS" (Serveur DNS) is not running »**, sévérité *Average*, détecté à 11:02:49.

![Alerte DNS sur DC02](images/12-alerte.png)

Le service est relancé :

```
Start-Service DNS
```

Au contrôle suivant, le problème passe en **RESOLVED** à 11:04:49 : Zabbix enregistre l'heure de la panne, l'heure du retour et sa durée, **2 minutes**.

![Alerte résolue](images/13-alerte-resolue.png)

Personne n'a eu à signaler l'incident : il est détecté, horodaté et clos automatiquement.

## Questions pour l'oral

- **Pourquoi superviser ?** Pour détecter une panne avant qu'un utilisateur la signale, et suivre l'évolution des ressources (disque qui se remplit, processeur saturé).
- **Pourquoi l'appliance plutôt qu'une installation à la main ?** Elle déploie un serveur Zabbix complet en quelques minutes ; le temps gagné est consacré à la supervision : agents, déclencheurs, alertes.
- **Comment avez-vous diagnostiqué l'erreur de base de données ?** En comparant la configuration de l'interface et du serveur avec les comptes réellement présents dans la base, puis en comptant les tables : la configuration était provisoire et le schéma incomplet.
- **Pourquoi deux comptes de base différents ?** Moindre privilège : l'interface web, exposée aux utilisateurs, n'a pas le droit de modifier la structure de la base.
- **Comment Zabbix sait-il qu'un service est arrêté ?** Le modèle Windows découvre les services en démarrage automatique et crée un déclencheur pour chacun : si l'état n'est plus « en cours d'exécution », un problème est ouvert.
- **Pourquoi limiter le port 10050 au serveur Zabbix ?** Seul le serveur de supervision a besoin d'interroger l'agent : n'importe quelle autre machine se voit refuser l'accès.
- **Pourquoi tester sur DC02 et pas DC01 ?** Pour provoquer la panne sans couper le DNS des autres machines : DC01 continue de répondre.
- **Zabbix ou Grafana ?** Zabbix collecte les données et déclenche les alertes ; Grafana les met en forme dans des tableaux de bord.
