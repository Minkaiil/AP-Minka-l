# Veeam Backup & Replication - sauvegarde des serveurs

| | |
| --- | --- |
| **Atelier** | AP 1, chantier 3 |
| **Objectif** | Sauvegarder automatiquement le serveur critique de l'infrastructure (`DC01`) et prouver qu'on sait le restaurer |
| **Prérequis** | [Active Directory et DNS](../../Infrastructure/Active-Directory/Active-Directory.md) |
| **État** | **En cours** : DC01 sauvegardé avec succès, test de restauration à faire |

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
| 8 | Tester les restaurations | À faire |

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

| Réglage | Valeur |
| --- | --- |
| Nom | `Depot-SRV-VEEAM-V` |
| Description | Disque V: ReFS, sauvegardes des serveurs redone.local |
| Chemin | `V:\Backup` |
| Tâches simultanées | **1** (4 par défaut, visible sur la capture) : une seule sauvegarde à la fois, pour ne pas saturer le serveur |

![Chemin du dépôt](images/16-depot-chemin.png)

Le dépôt est de type Windows, hébergé par `SRV-VEEAM.redone.local`, avec une capacité de 99,9 Go dont 98,8 Go libres. Le volume étant en ReFS, Veeam utilise le Fast Clone.

![Dépôt de sauvegarde](images/17-depot.png)

## 8. Machines à protéger

Les machines Windows sont regroupées dans un **groupe de protection** (*Inventory > Physical and Cloud Infrastructure > Create Protection Group*). Veeam s'y connecte et y installe lui-même son agent : rien n'est fait à la main sur les machines.

| Réglage | Valeur |
| --- | --- |
| Nom | `PG-Serveurs-Windows` |
| Type | Ordinateurs individuels |
| Machines | `dc01.redone.local`, `dc02.redone.local`, `client01.redone.local` |
| Identifiants | `REDONE\Administrateur`, enregistré une fois dans Veeam (*Stored*) |

Les machines sont déclarées par leur **nom DNS**, pas par leur adresse IP : le groupe reste valable si une adresse change.

Le groupe rassemble les machines Windows du domaine et y prépare l'agent ; le choix de celles qui sont réellement sauvegardées se fait dans le job (section 9).

![Machines du groupe de protection](images/18-groupe-machines.png)

**Dépannage** : au premier test, `client01` échouait alors que les deux contrôleurs de domaine passaient. Le nom était bien résolu (`nslookup` → 10.2.81.10) et le poste bien sur le profil réseau du domaine, mais le **pare-feu de Windows 11** bloque par défaut le partage de fichiers (SMB, partage administratif `ADMIN$` utilisé pour copier l'agent) et le ping. Sur un contrôleur de domaine, ces règles sont ouvertes d'office (SYSVOL, NETLOGON). Le groupe de règles est activé sur le poste par son identifiant, indépendant de la langue de Windows :

```
Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28502"
```

Le test de connexion réussit alors sur les trois machines.

![Test de connexion](images/19-test-connexion.png)

Veeam enregistre le groupe et prépare le déploiement.

![Création du groupe](images/20-deploiement.png)

L'agent est **installé** sur les trois machines, toutes en ligne : deux Windows Server 2022 et un Windows 11 25H2.

![Agents installés](images/21-machines-protegees.png)

## 9. Job de sauvegarde

*Home > Backup Job > Windows computer*, en mode **Server** géré par le serveur de sauvegarde (*Managed by backup server*) : c'est Veeam qui pilote l'agent installé sur la machine.

Le job protège **DC01** seulement. Le périmètre est choisi machine par machine : on sauvegarde ce qui contient des données uniques et difficiles à reconstruire, dans la limite d'un dépôt de 100 Go et d'un serveur de sauvegarde à 4 vCPU.

| Machine | Sauvegardée | Pourquoi |
| --- | --- | --- |
| `DC01` | **Oui**, par ce job | Porte l'Active Directory et le DNS : c'est le cœur du domaine |
| `DC02` | Non | Se reconstruit à partir de `DC01` par la réplication de l'annuaire ; son agent est installé, il peut être ajouté au job si besoin |
| `CLIENT01` | Non | Poste de travail : il se réinstalle, les données des utilisateurs sont sur le lecteur `S:` (TrueNAS) |
| `SRV-GLPI` | Non (piste) | Demande l'agent Veeam pour Linux, dont la compatibilité avec Debian 13 reste à vérifier |
| TrueNAS | Non | Ses données se protègent par les instantanés ZFS du NAS lui-même |

![Machine protégée](images/22-job-machines.png)

La sauvegarde est planifiée **chaque jour à 12h30**, avec **3 nouvelles tentatives** espacées de 10 minutes en cas d'échec. En production, elle tournerait la nuit, hors des heures de travail ; dans le laboratoire, les VM ne fonctionnent que pendant les séances, d'où un horaire de mi-journée.

![Planification](images/23-job-planification.png)

| Réglage | Valeur | Pourquoi |
| --- | --- | --- |
| Nom | `Job-Server-Windows` | |
| Mode de sauvegarde | Ordinateur entier | Image complète : restauration d'un fichier comme de la machine entière |
| Dépôt | `Depot-SRV-VEEAM-V` | Disque `V:` en ReFS |
| Rétention | 7 jours | Une semaine de points de restauration |
| Traitement applicatif | Activé (`REDONE\Administrateur`) | Sauvegarde **cohérente de l'Active Directory** : Veeam fige proprement la base pendant la copie (VSS) |
| Compression | *Dedupe-friendly* | Moins de charge processeur sur le serveur de sauvegarde |

![Résumé du job](images/24-job-resume.png)

Pour ne pas saturer le serveur de sauvegarde, le dépôt traite **une tâche à la fois**, et les dossiers de Veeam et le disque `V:` sont **exclus de l'analyse antivirus** (recommandation de Veeam : sinon Defender analyse chaque bloc écrit) :

```
Add-MpPreference -ExclusionPath "V:\", "C:\Program Files\Veeam", "C:\ProgramData\Veeam", "C:\Program Files\PostgreSQL"
```

### Première sauvegarde

La première sauvegarde est **complète** et se termine en **Success**, sans avertissement ni erreur, en 15 minutes 52 :

| Mesure | Valeur | Lecture |
| --- | --- | --- |
| Données traitées | 13,4 Go | Les blocs utilisés du disque de `DC01`, pas sa taille totale |
| Données transférées | **7,3 Go** | Après compression et déduplication : un gain de **1,7×** |
| Débit | 52 Mo/s | |
| Goulot d'étranglement | Réseau | Le réseau virtuel partagé du Proxmox de la classe limite le débit, pas le serveur de sauvegarde |

![Première sauvegarde de DC01 réussie](images/25-job-succes.png)

Les sauvegardes suivantes sont **incrémentales** : seuls les blocs modifiés depuis la veille sont copiés, quelques centaines de Mo, en quelques minutes.

## Questions pour l'oral

- **Pourquoi un serveur de sauvegarde dédié ?** Si un serveur de production tombe, ses sauvegardes sont ailleurs et restent disponibles.
- **Pourquoi un disque séparé pour les sauvegardes ?** Une panne ou une réinstallation du système n'emporte pas les sauvegardes.
- **Pourquoi ReFS ?** Le Fast Clone accélère les sauvegardes complètes et économise de l'espace.
- **Qu'est-ce que la règle 3-2-1 ?** 3 copies des données, sur 2 supports différents, dont 1 hors site.
- **Pourquoi vérifier l'empreinte SHA-256 de l'ISO ?** Pour s'assurer que le fichier n'a été ni corrompu au téléchargement ni modifié : seul un fichier identique à celui de l'éditeur donne la même empreinte.
- **Pourquoi le logiciel sur `C:` et les données sur `V:` ?** Le disque système reste léger et une réinstallation de Windows n'emporte pas les données de sauvegarde.
- **Pourquoi le déploiement a-t-il d'abord échoué sur le poste client ?** Le pare-feu de Windows 11 bloquait le partage de fichiers utilisé pour copier l'agent. En entreprise, on ouvrirait ces règles sur tous les postes par GPO.
- **Pourquoi ne sauvegarder que DC01 ?** On sauvegarde ce qui est unique et difficile à reconstruire : DC02 se reconstruit par réplication, un poste se réinstalle. Le périmètre tient aussi compte des ressources du serveur de sauvegarde.
- **Pourquoi un traitement applicatif sur un contrôleur de domaine ?** Sans lui, la base de l'annuaire serait copiée en cours d'écriture et pourrait être incohérente à la restauration.
- **Pourquoi exclure les sauvegardes de l'antivirus ?** Defender analyserait chaque bloc écrit par Veeam : double charge processeur et sauvegardes ralenties.
- **Que veut dire « Transferred 7,3 Go (1,7x) » ?** Veeam a lu 13,4 Go de blocs utilisés et n'en a écrit que 7,3 Go grâce à la compression et à la déduplication.
- **Pourquoi tester les restaurations ?** Une sauvegarde qui n'a jamais été restaurée n'est pas une preuve : c'est la restauration qui compte.
