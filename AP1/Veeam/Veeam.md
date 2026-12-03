# Veeam Backup & Replication - sauvegarde des serveurs

| | |
| --- | --- |
| **Atelier** | AP 1, chantier 3 |
| **Objectif** | Sauvegarder automatiquement le serveur critique de l'infrastructure (`DC01`) et prouver qu'on sait le restaurer |
| **Prérequis** | [Active Directory et DNS](../../Infrastructure/Active-Directory/Active-Directory.md) |
| **État** | **Réalisé** : DC01 sauvegardé chaque jour, restauration testée |

## Plan

| # | Étape | État |
| --- | --- | --- |
| 1 | Créer la VM `SRV-VEEAM` | Réalisé |
| 2 | Installer Windows Server 2022 | Réalisé |
| 3 | Réseau, nom et domaine | Réalisé |
| 4 | Disque des sauvegardes `V:` en ReFS | Réalisé |
| 5 | Installer Veeam Backup & Replication 13.1 (Community Edition) | Réalisé |
| 6 | Déclarer le dépôt de sauvegarde | Réalisé |
| 7 | Sauvegarder DC01 (job planifié) | Réalisé |
| 8 | Tester une restauration | Réalisé |

## Veeam en quelques mots

**Veeam Backup & Replication** est un logiciel de sauvegarde et de restauration. Un serveur central copie régulièrement les machines vers un stockage de sauvegarde et sait les restaurer après une panne, une erreur humaine ou un rançongiciel. L'édition **Community**, gratuite, protège jusqu'à 10 machines.

| Terme | Sens |
| --- | --- |
| Serveur de sauvegarde | Machine où Veeam est installé ; il pilote tout |
| Dépôt (repository) | Emplacement où sont stockées les sauvegardes |
| Job | Tâche de sauvegarde : quoi, quand, combien de versions garder |
| Point de restauration | Version sauvegardée à une date donnée |
| Complète / incrémentale | La complète copie tout ; l'incrémentale seulement ce qui a changé |
| Agent | Logiciel installé dans une machine pour la sauvegarder de l'intérieur |
| Règle 3-2-1 | 3 copies, sur 2 supports différents, dont 1 hors site |

## 1. Valeurs retenues

| Paramètre | Valeur |
| --- | --- |
| Nom de la VM (Proxmox) | `SRV-VEEAM`, VMID 606, pool `Minkail` |
| Système | Windows Server 2022 Standard Evaluation (expérience de bureau) |
| Processeur, mémoire | 2 sockets × 2 cœurs (4 vCPU), 8 Gio |
| Disque système | 80 Gio, `C:` |
| Disque des sauvegardes | 100 Gio, `V:` (`Sauvegardes`), ReFS 64 Ko |
| Réseau | pont `vmbr2`, **VLAN 600**, Intel E1000 |
| Logiciel | Veeam Backup & Replication **13.1.2.57**, Community Edition |
| Nom | `srv-veeam.redone.local`, membre du domaine, OU `Serveurs` |
| Adresse IP | 10.2.81.7/24, passerelle 10.2.81.1 |
| DNS | 10.2.81.2 (`DC01`), puis 10.2.81.3 (`DC02`) |

## 2. Créer la machine virtuelle

Même configuration que `DC01`, éprouvée : démarrage UEFI (OVMF) avec disque EFI, disque IDE et carte Intel E1000, reconnus par Windows sans pilote supplémentaire. 8 Gio de mémoire : Veeam s'appuie sur une base PostgreSQL.

![Récapitulatif de la VM](images/01-vm-confirmation.png)

Un **second disque de 100 Gio** est ajouté pour les sauvegardes : elles ne doivent pas être sur le même disque que le système.

![Matériel de la VM](images/02-vm-materiel.png)

## 3. Installer Windows Server 2022

Édition **Standard Evaluation (expérience de bureau)**, comme `DC01`.

![Choix de l'édition](images/03-edition.png)

Windows est installé sur le **lecteur 0 (80 Go)** ; le lecteur 1 (100 Go) reste vierge pour les sauvegardes.

![Choix du disque](images/04-disque-installation.png)

## 4. Réseau, nom et domaine

Adresse fixe, DNS des deux contrôleurs de domaine (`ncpa.cpl`).

![Configuration IPv4](images/05-ip.png)

`DC01` répond et le domaine `redone.local` est résolu par ses deux contrôleurs.

![Tests réseau](images/06-test-reseau.png)

Renommage en `SRV-VEEAM` et jonction au domaine `redone.local` en une seule opération (`sysdm.cpl`), avec le compte `REDONE\Administrateur`.

![Jonction au domaine](images/07-domaine.png)

Sur `DC01`, l'ordinateur est rangé dans l'OU **Serveurs**. En rejoignant le domaine, la machine s'est **enregistrée toute seule dans le DNS** : `srv-veeam.redone.local` → 10.2.81.7.

```
Get-ADComputer SRV-VEEAM | Move-ADObject -TargetPath "OU=Serveurs,DC=redone,DC=local"
Get-ADComputer SRV-VEEAM | Select-Object Name, DistinguishedName
nslookup srv-veeam.redone.local
```

![Ordinateur dans l'OU Serveurs et enregistrement DNS](images/08-ad-dns.png)

## 5. Disque des sauvegardes

Dans la *Gestion des disques* (`diskmgmt.msc`), le disque 1 est initialisé en **GPT** puis formaté :

| Réglage | Valeur | Pourquoi |
| --- | --- | --- |
| Lettre | `V:` | V comme Veeam |
| Système de fichiers | **ReFS** | Format recommandé par Veeam pour un dépôt : avec le *Fast Clone*, les blocs déjà sauvegardés ne sont pas recopiés mais référencés, les sauvegardes complètes sont plus rapides et prennent moins de place |
| Unité d'allocation | **64 Ko** | Taille recommandée par Veeam pour ReFS |
| Nom | `Sauvegardes` | |

![Formatage en ReFS 64 Ko](images/09-format-refs.png)

![Volume V: Sauvegardes](images/10-disque-sauvegardes.png)

## 6. Installer Veeam Backup & Replication

### Téléchargement et vérification

L'image ISO (18,9 Go) est téléchargée depuis la page officielle de la Community Edition (`veeam.com/fr/products/free/backup-recovery-download.html`), qui ne demande pas de compte. Son empreinte est comparée à celle publiée par Veeam pour s'assurer que le fichier est intact et authentique :

```
cd $env:USERPROFILE\Downloads
Get-FileHash .\VeeamBackup*.iso -Algorithm SHA256
```

L'empreinte obtenue est identique à celle affichée sur la page de téléchargement (`659b…3eae`).

### Assistant d'installation

L'ISO est montée (double-clic), puis *Setup.exe > Install Veeam Backup & Replication*.

**Licence** : aucun fichier de licence, l'édition **Community** (10 instances) s'active d'elle-même.

![Licence Community](images/11-licence.png)

**Emplacements** : le programme reste sur `C:`, tandis que le catalogue des fichiers sauvegardés et le cache de restauration instantanée sont placés par Veeam sur `V:`, le volume le plus spacieux. Le disque système ne contient donc que le logiciel.

![Emplacements des données](images/12-emplacements.png)

**Récapitulatif** : compte de service **LOCAL SYSTEM**, base **PostgreSQL** locale (`VeeamBackup`, port 5432), port principal **443** et API REST **9419**, valeurs par défaut.

![Récapitulatif avant installation](images/13-recapitulatif.png)

| Réglage | Valeur | Rôle |
| --- | --- | --- |
| Compte de service | LOCAL SYSTEM | Les services Veeam tournent avec les droits du système local |
| Base de données | PostgreSQL 17, `VeeamBackup` | Configuration, jobs, historique des sauvegardes |
| Port principal | 443 (HTTPS) | Depuis la v13, tout le trafic Veeam passe chiffré par ce port unique (proxy inverse) |
| Port API REST | 9419 | Pilotage de Veeam par scripts ou logiciels tiers |

L'installation se termine sans erreur.

![Installation terminée](images/14-installation-terminee.png)

L'ISO est ensuite démontée et supprimée pour libérer 19 Go sur `C:`. La console *Veeam Backup & Replication Console*, créée sur le bureau, se connecte au serveur de sauvegarde local (`localhost`).

![Connexion de la console](images/15-connexion-console.png)

## 7. Dépôt de sauvegarde

À l'installation, Veeam a créé un dépôt par défaut sur le plus grand volume, `V:\Backup`. Il est conservé plutôt que d'en créer un second sur le même disque, et renommé pour être identifiable (*Backup Infrastructure > Backup Repositories > Properties*) :

| Réglage | Valeur | Pourquoi |
| --- | --- | --- |
| Nom | `Depot-SRV-VEEAM-V` | Identifiable au premier coup d'œil |
| Description | Disque V: ReFS, sauvegardes des serveurs redone.local | |
| Chemin | `V:\Backup` | Disque dédié aux sauvegardes |
| Tâches simultanées | **1** | Une seule sauvegarde à la fois, pour ne pas saturer le serveur |

Le dépôt est de type Windows, hébergé par `SRV-VEEAM.redone.local`, avec une capacité de 99,9 Go. Le volume étant en ReFS, Veeam utilise le Fast Clone.

![Dépôt de sauvegarde](images/16-depot.png)

Les dossiers de Veeam et le disque `V:` sont **exclus de l'analyse antivirus**, comme le recommande Veeam : sinon Defender analyse chaque bloc écrit, ce qui double la charge du processeur.

```
Add-MpPreference -ExclusionPath "V:\", "C:\Program Files\Veeam", "C:\ProgramData\Veeam", "C:\Program Files\PostgreSQL"
```

## 8. Périmètre de sauvegarde

On sauvegarde ce qui contient des données uniques et difficiles à reconstruire, dans la limite d'un dépôt de 100 Go et d'un serveur de sauvegarde à 4 vCPU :

| Machine | Sauvegardée | Pourquoi |
| --- | --- | --- |
| `DC01` | **Oui** | Porte l'Active Directory et le DNS : c'est le cœur du domaine |
| `DC02` | Non | Se reconstruit à partir de `DC01` par la réplication de l'annuaire |
| `CLIENT01` | Non | Poste de travail : il se réinstalle, les données des utilisateurs sont sur le lecteur `S:` (TrueNAS) |
| `SRV-GLPI` | Non (piste) | Demande l'agent Veeam pour Linux, dont la compatibilité avec Debian 13 reste à vérifier |
| TrueNAS | Non | Ses données se protègent par les instantanés ZFS du NAS lui-même |

## 9. Job de sauvegarde

*Home > Backup Job > Windows computer*, en mode **Server** géré par le serveur de sauvegarde (*Managed by backup server*). `DC01` est ajouté par son **nom DNS** (`dc01.redone.local`) avec le compte `REDONE\Administrateur`, enregistré une fois dans Veeam : Veeam s'y connecte et **installe lui-même son agent**, rien n'est fait à la main sur le serveur.

![Machine protégée](images/17-job-machine.png)

La sauvegarde est planifiée **chaque jour à 12h30**, avec **3 nouvelles tentatives** espacées de 10 minutes en cas d'échec. En production, elle tournerait la nuit, hors des heures de travail ; dans le laboratoire, les VM ne fonctionnent que pendant les séances, d'où un horaire de mi-journée.

![Planification](images/18-job-planification.png)

| Réglage | Valeur | Pourquoi |
| --- | --- | --- |
| Nom | `Job-Server-Windows` | |
| Mode de sauvegarde | Ordinateur entier | Image complète : restauration d'un fichier comme de la machine entière |
| Dépôt | `Depot-SRV-VEEAM-V` | Disque `V:` en ReFS |
| Rétention | 7 jours | Une semaine de points de restauration, les plus anciens sont supprimés automatiquement |
| Traitement applicatif | Activé (`REDONE\Administrateur`) | Sauvegarde **cohérente de l'Active Directory** : Veeam fige proprement la base pendant la copie (VSS) |
| Compression | *Dedupe-friendly* | Moins de charge processeur sur le serveur de sauvegarde |

![Résumé du job](images/19-job-resume.png)

## 10. Sauvegardes

### Première sauvegarde : complète

Elle se termine en **Success**, sans avertissement ni erreur, en 15 min 52 :

| Mesure | Valeur | Lecture |
| --- | --- | --- |
| Données traitées | 13,4 Go | Les blocs utilisés du disque de `DC01`, pas sa taille totale |
| Données transférées | **7,3 Go** | Après compression et déduplication : un gain de **1,7×** |
| Goulot d'étranglement | Réseau | Le réseau virtuel partagé du Proxmox de la classe limite le débit |

![Sauvegarde complète](images/20-sauvegarde-complete.png)

### Sauvegarde suivante : incrémentale

Seuls les blocs modifiés depuis la sauvegarde précédente sont lus et copiés : **344 Mo** transférés au lieu de 7,3 Go, en **2 min 51** au lieu de 15 min 52.

![Sauvegarde incrémentale](images/21-sauvegarde-incrementale.png)

## 11. Restauration d'un fichier

Scénario : un fichier est supprimé par erreur sur `DC01`.

1. Sur `DC01`, un fichier témoin `C:\Test\document test.txt` est créé, puis sauvegardé par le job.
2. Le fichier est supprimé et la corbeille vidée.
3. Dans Veeam : *Home > Backups > Disk > Job-Server-Windows*, clic droit sur `dc01.redone.local` > *Restore guest files > Microsoft Windows*, dernier point de restauration > *Browse*.
4. Le **Backup Browser** affiche le disque de `DC01` tel qu'il était au moment de la sauvegarde. Clic droit sur le fichier > *Restore > Overwrite* : il est remis à sa place d'origine.

La restauration réussit : 1 fichier, 0 erreur, en 3 secondes.

![Restauration du fichier](images/22-restauration.png)

Le fichier est de retour sur `DC01`, avec sa date de modification d'origine.

![Fichier restauré](images/23-fichier-restaure.png)

## Questions pour l'oral

- **Pourquoi un serveur de sauvegarde dédié ?** Si un serveur de production tombe, ses sauvegardes sont ailleurs et restent disponibles.
- **Pourquoi un disque séparé pour les sauvegardes ?** Une panne ou une réinstallation du système n'emporte pas les sauvegardes.
- **Pourquoi ReFS ?** Le Fast Clone accélère les sauvegardes complètes et économise de l'espace.
- **Pourquoi vérifier l'empreinte SHA-256 de l'ISO ?** Pour s'assurer que le fichier n'a été ni corrompu au téléchargement ni modifié : seul un fichier identique à celui de l'éditeur donne la même empreinte.
- **Pourquoi le logiciel sur `C:` et les données sur `V:` ?** Le disque système reste léger et une réinstallation de Windows n'emporte pas les données de sauvegarde.
- **Pourquoi ne sauvegarder que DC01 ?** On sauvegarde ce qui est unique et difficile à reconstruire : DC02 se reconstruit par réplication, un poste se réinstalle. Le périmètre tient aussi compte des ressources du serveur de sauvegarde.
- **Pourquoi un traitement applicatif sur un contrôleur de domaine ?** Sans lui, la base de l'annuaire serait copiée en cours d'écriture et pourrait être incohérente à la restauration.
- **Pourquoi exclure les sauvegardes de l'antivirus ?** Defender analyserait chaque bloc écrit par Veeam : double charge processeur et sauvegardes ralenties.
- **Complète ou incrémentale ?** La complète copie tous les blocs utilisés (7,3 Go ici) ; l'incrémentale seulement ceux qui ont changé (344 Mo), d'où une sauvegarde quotidienne rapide et légère.
- **Que veut dire « Overwrite » à la restauration ?** Le fichier est remis à son emplacement d'origine ; « Keep » le restaurerait à côté sous un autre nom, si l'original existe encore.
- **Qu'est-ce que la règle 3-2-1, et où en est-on ?** 3 copies, sur 2 supports différents, dont 1 hors site. Ici : les données et une copie sur `V:`. Une copie de sauvegarde vers TrueNAS ajouterait le second support.
- **Pourquoi tester les restaurations ?** Une sauvegarde qui n'a jamais été restaurée n'est pas une preuve : c'est la restauration qui compte.
