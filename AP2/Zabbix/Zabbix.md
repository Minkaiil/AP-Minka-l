# Zabbix - supervision des serveurs

| | |
| --- | --- |
| **Atelier** | AP 2, chantier 1 |
| **Objectif** | Superviser les serveurs de l'infrastructure et être alerté dès qu'un incident survient |
| **Prérequis** | [Active Directory et DNS](../../Infrastructure/Active-Directory/Active-Directory.md) |
| **État** | **En cours** : machine virtuelle créée |

## Plan

| # | Étape | État |
| --- | --- | --- |
| 1 | Créer la VM `SRV-ZABBIX` | Réalisé |
| 2 | Installer l'appliance Zabbix | À faire |
| 3 | Réseau, nom et DNS | À faire |
| 4 | Première connexion à l'interface web | À faire |
| 5 | Agents Zabbix sur DC01, DC02, SRV-GLPI et SRV-VEEAM | À faire |
| 6 | Déclencheurs et test d'une alerte | À faire |

## 1. Valeurs retenues

| Paramètre | Valeur |
| --- | --- |
| Nom de la VM (Proxmox) | `SRV-ZABBIX`, VMID 607, pool `Minkail` |
| Système | Zabbix Appliance 7.4.14 (image officielle, installation par le réseau) |
| Processeur, mémoire | 2 sockets × 2 cœurs (4 vCPU), 4 Gio |
| Disque | 32 Gio sur `Raid5-VMs` |
| Réseau | pont `vmbr2`, **VLAN 600**, VirtIO |
| Nom | `srv-zabbix.redone.local` |
| Adresse IP | 10.2.81.8/24, passerelle 10.2.81.1 |
| DNS | 10.2.81.2 (`DC01`), puis 10.2.81.3 (`DC02`) |

## 2. Créer la machine virtuelle

L'**appliance Zabbix** est une image officielle qui installe en une fois le système, le serveur Zabbix, l'interface web et la base de données, déjà configurés ensemble. Elle évite d'installer et de relier chaque composant à la main.

![Récapitulatif de la VM](images/01-vm-confirmation.png)

## Questions pour l'oral

- **Pourquoi superviser ?** Pour détecter une panne avant qu'un utilisateur la signale, et suivre l'évolution des ressources (disque qui se remplit, processeur saturé).
- **Pourquoi l'appliance plutôt qu'une installation à la main ?** Elle déploie un serveur Zabbix complet et cohérent en quelques minutes ; le temps gagné est consacré à la supervision elle-même : agents, déclencheurs, alertes.
- **Zabbix ou Grafana ?** Zabbix collecte les données et déclenche les alertes ; Grafana les met en forme dans des tableaux de bord.
