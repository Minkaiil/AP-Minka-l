# Architecture du réseau

## Ressources attribuées

| Ressource | Plage |
| --- | --- |
| Réseaux IP | 10.2.81.0/24 à 10.2.100.0/24 |
| VLAN ID | 600 à 699 |
| VMID Proxmox | 600 à 699 |

## Plateforme

| Élément | Valeur |
| --- | --- |
| Hyperviseur | Proxmox VE 9, nœud `pve` |
| Stockage des VM | `Raid5-VMs` |
| Pont réseau | `vmbr2`, avec gestion des VLAN : le tag est posé sur la carte réseau de chaque VM |
| Passerelle de chaque réseau | adresse .1, portée par le pare-feu pfSense de la plateforme (VLAN créés par l'équipe réseau de la classe) |
| Domaine Active Directory | `redone.local` |

## Plan d'adressage du VLAN 600

Toutes les machines ont une **adresse fixe**. Avec une dizaine de machines, l'attribution manuelle reste simple, et chaque serveur garde toujours la même adresse, ce qu'exigent les enregistrements DNS. Les adresses sont réservées par plage :

| Plage | Usage |
| --- | --- |
| 10.2.81.1 | Passerelle (pfSense de la plateforme) |
| 10.2.81.2 à 10.2.81.9 | Serveurs |
| 10.2.81.10 et au-delà | Postes de travail |

| Machine | VMID | IP | Rôle | Partie |
| --- | --- | --- | --- | --- |
| `DC01` | 600 | 10.2.81.2 | Contrôleur de domaine, DNS | Infrastructure |
| `DC02` | 602 | 10.2.81.3 | Second contrôleur de domaine, DNS | Infrastructure |
| `truenas` | 603 | 10.2.81.4 | Serveur de fichiers TrueNAS | Infrastructure |
| `debian` | 604 | 10.2.81.5 | Poste Debian (TP) | Infrastructure |
| `SRV-GLPI` | 605 | 10.2.81.6 | GLPI : parc et tickets | AP 1 |
| `SRV-VEEAM` | 606 | 10.2.81.7 | Sauvegarde Veeam | AP 1 |
| `SRV-ZABBIX` | 607 | 10.2.81.8 | Supervision Zabbix et Grafana | AP 2 |
| `CLIENT01` | 601 | 10.2.81.10 | Poste Windows 11 | Infrastructure |

## Zones de RedOne et plan d'adressage prévu

Le contexte découpe l'entreprise en 12 zones. Je les répartis sur mes réseaux avec la règle **VLAN 600 + n ↔ 10.2.(81 + n).0/24**. Ce plan est **prévu** : seul le VLAN 600 est en service pour l'instant.

| VLAN | Réseau | Zone |
| --- | --- | --- |
| 600 | 10.2.81.0/24 | Serveurs |
| 601 | 10.2.82.0/24 | Réseau & Système |
| 602 | 10.2.83.0/24 | Direction / DSI |
| 603 | 10.2.84.0/24 | RH / Compta / Juridique / Secrétariat administratif |
| 604 | 10.2.85.0/24 | Communication / Rédaction |
| 605 | 10.2.86.0/24 | Développement |
| 606 | 10.2.87.0/24 | Commercial |
| 607 | 10.2.88.0/24 | Labo-Recherche |
| 608 | 10.2.89.0/24 | Accueil |
| 609 | 10.2.90.0/24 | Visiteurs (Wi-Fi invité) |
| 610 | 10.2.91.0/24 | Démonstration |
| 611 | 10.2.92.0/24 | Sortie |

Les visiteurs médicaux, qui travaillent sur le terrain, n'ont pas de VLAN dans ce plan : ils ont en revanche une OU dans l'annuaire.

## Règles de filtrage du contexte

- Chaque VLAN, sauf Visiteurs, peut accéder uniquement aux VLAN **Serveurs** et **Sortie**.
- Le VLAN **Visiteurs** peut seulement interroger les serveurs **DNS** et **DHCP** et sortir sur Internet.

Ce plan décrit le contexte cible ; seul le VLAN 600 (Serveurs) est déployé dans ce laboratoire.

## Flux en place

1. Les machines utilisent `10.2.81.2` (`DC01`) puis `10.2.81.3` (`DC02`) comme serveurs DNS pour résoudre `redone.local`.
2. Elles joignent `DC01` ou `DC02` pour l'authentification et les stratégies de groupe.
3. Les postes montent le lecteur `S:` sur le partage SMB `Services` de `truenas`.
4. GLPI vérifie les mots de passe des employés auprès de l'annuaire (LDAP, port 389).
5. L'accès à Internet passe par la passerelle `10.2.81.1`.
6. `SRV-ZABBIX` interroge les agents des serveurs sur le port 10050 ; Grafana lit les données de Zabbix en local.
7. Veeam sauvegarde `DC01` vers `SRV-VEEAM`.
