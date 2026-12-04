# AP 2 - Supervision de l'infrastructure : Zabbix et Grafana

> État : **en cours**. Cet atelier s'appuie sur l'[infrastructure de base](../Infrastructure/README.md) et les services de l'[AP 1](../AP1/README.md).

## Contexte

L'infrastructure compte maintenant plusieurs serveurs dont dépendent les utilisateurs : contrôleurs de domaine (annuaire, DNS), serveur de fichiers, GLPI et sauvegarde. Sans supervision, une panne n'est découverte que lorsqu'un utilisateur la signale.

## Objectif

- **Superviser** les serveurs avec **Zabbix** : disponibilité, processeur, mémoire, disques et services critiques.
- **Alerter** dès qu'un incident survient (service arrêté, disque plein, machine injoignable), et le prouver par un test.
- **Visualiser** l'état de l'infrastructure dans un tableau de bord **Grafana**.

Zabbix collecte les données et déclenche les alertes ; Grafana les met en forme. La détection des incidents est prioritaire, la visualisation vient ensuite.

## Chantiers

| # | Chantier | Page | État |
| --- | --- | --- | --- |
| 1 | Serveur Zabbix (appliance) et supervision des serveurs | [Zabbix](Zabbix/Zabbix.md) | En cours |
| 2 | Tableau de bord Grafana | à venir | À venir |

## Machine ajoutée

| Machine | VMID | Nom | IP | Rôle |
| --- | --- | --- | --- | --- |
| `SRV-ZABBIX` | 607 | `srv-zabbix.redone.local` | 10.2.81.8 | Serveur Zabbix 7.4 (appliance), puis Grafana |

## Serveurs supervisés

| Machine | Ce qui est surveillé |
| --- | --- |
| `DC01`, `DC02` | Disponibilité, ressources, services Active Directory et DNS |
| `SRV-GLPI` | Disponibilité, ressources, Apache et MariaDB |
| `SRV-VEEAM` | Disponibilité, ressources, services Veeam, espace libre sur `V:` |
