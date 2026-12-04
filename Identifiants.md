# Identifiants du laboratoire

> Ces comptes et mots de passe sont ceux du **laboratoire `redone.local`**, isolé sur le Proxmox de la classe. Ils sont publiés ici pour que les correcteurs puissent se connecter aux machines. En entreprise, ils seraient tous différents, complexes, et rangés dans un gestionnaire de mots de passe ; les comptes par défaut seraient changés dès l'installation.

Retour à l'[accueil](README.md).

## Domaine Active Directory

| Compte | Mot de passe | Usage |
| --- | --- | --- |
| `REDONE\Administrateur` | `Admin123!` | Administrateur du domaine : `DC01`, `DC02`, jonction des machines, Veeam |
| Mode de restauration (DSRM), `DC01` et `DC02` | `Admin123!` | Réparation ou restauration de l'annuaire, hors domaine |
| Récupération AD | `Menfou-123` | Récupération de l'annuaire |
| Comptes des employés (`adavid`, `lperrin`, `khaddad`…) | nom de famille + `123!` (ex. `David123!`) | Ouverture de session, lecteur `S:`, GLPI |
| `REDONE\svc-glpi` | `Minka2026!` | Compte de service : lecture de l'annuaire par GLPI |

## Machines

| Machine | Adresse | Compte | Mot de passe |
| --- | --- | --- | --- |
| `DC01`, `DC02` | 10.2.81.2, 10.2.81.3 | `REDONE\Administrateur` | `Admin123!` |
| `CLIENT01` | 10.2.81.10 | un compte du domaine | voir ci-dessus |
| TrueNAS | `http://10.2.81.4` | `truenas_admin` | `root` |
| TrueNAS (console) | | `root` | `root` |
| Poste Debian (TP) | 10.2.81.5 | `root` | `Admin123!` |
| `SRV-GLPI` | 10.2.81.6 | `minka` | `minka` |
| `SRV-GLPI` | | `root` | `root` |
| `SRV-VEEAM` | 10.2.81.7 | `Administrateur` (local) ou `REDONE\Administrateur` | `Admin123!` |
| `SRV-ZABBIX` | 10.2.81.8 | `root` | `zabbix` |

## Applications

| Application | Adresse | Compte | Mot de passe |
| --- | --- | --- | --- |
| GLPI | `http://srv-glpi.redone.local` | `glpi` (Super-Admin, *Base interne GLPI*) | `minka` |
| GLPI | | un employé (*AD redone.local*) | son mot de passe du domaine |
| Base GLPI (MariaDB) | `localhost` sur `SRV-GLPI` | `glpi` | `minka` |
| Veeam Backup & Replication | console sur `SRV-VEEAM` (`localhost`) | session Windows | `Admin123!` |
| Zabbix | `http://srv-zabbix.redone.local` | `Admin` | `zabbix` |
| Grafana | `http://srv-zabbix.redone.local:3000` | `admin` | `admin` |
| Base Zabbix (MySQL) | `localhost` sur `SRV-ZABBIX` | `zabbix_srv` (serveur), `zabbix_web` (interface) | `Minka2026!` |

## Annexe : routeur Cisco

| Équipement | Compte | Mot de passe |
| --- | --- | --- |
| `R-REDONE` | `admin-minka` | `Administrateur123!` |
| `R-REDONE` (secours) | | `Administarteur1234!` |
