# Infrastructure RedOne - Minkaïl (BTS SIO 2, option SISR)

Ce dépôt documente l'infrastructure que je construis pour mes deux ateliers professionnels (AP) : un système d'information d'entreprise virtualisé sur Proxmox, organisé autour d'Active Directory. Chaque page décrit une étape reproductible, avec mes valeurs, mes captures et les points à justifier à l'oral.

L'entreprise fictive est le laboratoire pharmaceutique **RedOne**, décrit dans le document de contexte « RedOne - Organisation » (CERTA, non reproduit ici).

## Organisation

Le travail se fait en trois temps :

1. **[Infrastructure de base](Infrastructure/README.md)** : domaine Active Directory, DNS, second contrôleur, postes clients et serveur de fichiers. C'est le socle commun aux deux ateliers.
2. **[AP 1](AP1/README.md)** : services d'infrastructure ajoutés sur ce socle (lecteur réseau des services, GLPI et sauvegarde Veeam).
3. **[AP 2](AP2/README.md)** : supervision de l'infrastructure avec Zabbix et Grafana.

Les comptes et mots de passe pour se connecter aux machines et aux applications sont dans **[Identifiants](Identifiants.md)**.

## Avancement

| Partie | Chantier | Page | État |
| --- | --- | --- | --- |
| Infrastructure | Architecture du réseau | [Architecture-du-reseau](Infrastructure/Architecture-du-reseau/Architecture-du-reseau.md) | Plan défini |
| Infrastructure | Serveur DC01 : VM, Windows Server, réseau | [Serveur](Infrastructure/Serveur/Serveur.md) | Réalisé |
| Infrastructure | Active Directory et DNS | [Active-Directory](Infrastructure/Active-Directory/Active-Directory.md) | Réalisé |
| Infrastructure | Structure d'OU | [Structure-OU](Infrastructure/Active-Directory/Structure-OU.md) | Réalisé |
| Infrastructure | Groupes et comptes utilisateurs | [Groupes-Comptes](Infrastructure/Active-Directory/Groupes-Comptes.md) | Réalisé |
| Infrastructure | Poste client Windows 11 | [Client-Windows11](Infrastructure/Client/Client-Windows11.md) | Réalisé |
| Infrastructure | AD secondaire | [AD-secondaire](Infrastructure/AD-secondaire/AD-secondaire.md) | Réalisé |
| Infrastructure | TrueNAS | [TrueNAS](Infrastructure/TrueNAS/TrueNAS.md) | Réalisé |
| Infrastructure | Poste client Debian 13 (TP) | [Client-Debian](Infrastructure/Client-Debian/Client-Debian.md) | Réalisé |
| AP 1 | Partages des services et lecteur S: par GPO | [Partages-Services](AP1/Partages-Services/Partages-Services.md) | Réalisé |
| AP 1 | GLPI | [GLPI](AP1/GLPI/GLPI.md) | Réalisé |
| AP 1 | Sauvegarde Veeam | [Veeam](AP1/Veeam/Veeam.md) | Réalisé |
| AP 2 | Supervision Zabbix | [Zabbix](AP2/Zabbix/Zabbix.md) | Réalisé |
| AP 2 | Tableau de bord Grafana | [Grafana](AP2/Grafana/Grafana.md) | Réalisé |
| Annexe | Routeur Cisco C1111-8P (mis de côté) | [Routeur-ISR1100](Annexes/Routeur-ISR1100/Routeur-ISR1100.md) | Mis de côté |

## TP de cours

Travaux pratiques réalisés sur les machines de l'infrastructure, hors ateliers professionnels.

| TP | Machine | Page |
| --- | --- | --- |
| Antivirus ClamAV : installation, temps réel, planification, ClamUI | Poste Debian 13 (604) | [ClamAV](TP/ClamAV/ClamAV.md) |

## Environnement

Les ressources qui me sont attribuées sur la plateforme Proxmox de la classe :

| Ressource | Plage |
| --- | --- |
| Réseaux IP | 10.2.81.0/24 à 10.2.100.0/24 |
| VLAN ID | 600 à 699 |
| VMID Proxmox | 600 à 699 |

Hyperviseur : Proxmox VE 9, nœud `pve`, stockage des VM `Raid5-VMs`, pont `vmbr2`. Domaine Active Directory : **`redone.local`** (NetBIOS `REDONE`). Toutes les machines ont une adresse fixe : le détail est dans le [plan d'adressage](Infrastructure/Architecture-du-reseau/Architecture-du-reseau.md#plan-dadressage-du-vlan-600).

## Organisation du dépôt

```
.
├── README.md                       Vue d'ensemble et avancement
├── Identifiants.md                 Comptes et mots de passe du laboratoire
├── Infrastructure/                 Infrastructure de base
│   ├── README.md                   Chantiers et machines
│   ├── Architecture-du-reseau/     Adressage, VLAN, flux
│   ├── Serveur/                    VM DC01, installation, réseau
│   ├── Active-Directory/           AD DS, DNS, OU, comptes, scripts
│   ├── Client/                     Poste Windows 11
│   ├── Client-Debian/              Poste Debian 13 (TP)
│   ├── AD-secondaire/              Second contrôleur DC02
│   └── TrueNAS/                    Serveur de fichiers
├── AP1/                            Services d'infrastructure
│   ├── README.md
│   ├── Partages-Services/          Lecteur S: par GPO
│   ├── GLPI/                       Parc et tickets
│   └── Veeam/                      Sauvegarde
├── AP2/                            Supervision
│   ├── README.md
│   ├── Zabbix/                     Serveur Zabbix
│   └── Grafana/                    Tableau de bord
├── Annexes/                        Travaux mis de côté (routeur Cisco)
└── TP/                             TP de cours (ClamAV)
```

## Conventions

- Une page par chantier : objectif, valeurs, étapes avec captures, vérifications, questions pour l'oral.
- Les captures sont dans le dossier `images/` de chaque page, numérotées dans l'ordre de lecture.
- Les noms de fichiers, d'OU et de groupes n'ont ni accent ni espace.
- Les comptes et mots de passe du laboratoire sont regroupés dans [Identifiants](Identifiants.md), pour l'accès des correcteurs.
