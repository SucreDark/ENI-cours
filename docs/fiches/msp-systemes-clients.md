---
tags:
  - Fiche mémo
---

# Fiche mémo – Mise en situation professionnelle : systèmes clients

<div class="fiche-actions" markdown="0"><button class="exo-btn" onclick="window.print()">🖨 Imprimer / PDF</button></div>

!!! info "Fiche générée automatiquement"
    Les « En bref » et les commandes de chaque module de ce cours, rien de plus.

## Partie 1 – Installation des systèmes

- 2 VM sous **VMware Workstation**, carte réseau en **Bridged**.
- Windows : CPU/RAM selon les recommandations Microsoft, disque 1 + disque additionnel de 40 Go.
- Debian : 1 vCPU, 2 Go, 20 Go + 40 Go, **partitionnement manuel** en laissant de l'espace libre.
- Faire un **schéma réseau** + un **tableau récapitulatif** (logins, noms, IP, CPU, RAM), puis tester les **ping**.

| Commande | Rôle |
|---|---|
| `/` | 17 Go |
| `/boot` | 512 Mo |
| `/home` | 1 Go |

[:octicons-arrow-right-24: Voir le module](../cours/msp-systemes-clients/p1-installation-systemes.md)

## Partie 2 – Utilisateurs et environnement

- Comptes = **1re lettre du prénom + nom** (ex. `rgrimes`) · groupes = **`grp_<service>`**, identiques sous Windows et Linux.
- Windows : groupes créés en **cmd** (`net localgroup`), en **PowerShell** (`New-LocalGroup`) et en **graphique** (`lusrmgr.msc`).
- Horaires de connexion : `net user cpeletier /times:L-V,09:00-12:00`.
- Debian : `groupadd`, `useradd -m -s -c -g -G`, mots de passe en masse avec `chpasswd`.
- Restrictions Windows par **GPO locale** (`gpedit.msc`) · Vim : `syntax on` + `set number`.

| Commande | Rôle |
|---|---|
| `-m` | crée le répertoire personnel |
| `-s` | shell de connexion |
| `-c` | commentaire (nom complet) |
| `-g` / `-G` | groupe principal / groupes secondaires |

[:octicons-arrow-right-24: Voir le module](../cours/msp-systemes-clients/p2-utilisateurs-environnement.md)

## Partie 3 – Stockage et ressources

- Windows : **DISKPART** → `convert mbr`, `create partition primary size=…`, `assign letter=`, `format fs=ntfs label=… quick`.
- Debian : 3 partitions sur `sdb` (PROFILS ext4, DATA ext4, LOGS **xfs**) · étiquettes `e2label` / `xfs_admin -L`.
- `/home` remplacé par **PROFILS**, **DATA** monté sur `/services` · setGID (`chmod 2775` / `2770`) pour que les fichiers héritent du groupe.
- Partage **caché** = nom finissant par **`$`** · `New-SmbShare` · lecteur réseau **U:**.
- Imprimante HP partagée + **pool** de 2 Xerox (19h–3h, compta seulement), 2 files avec **priorité**, spouleur déplacé.

[:octicons-arrow-right-24: Voir le module](../cours/msp-systemes-clients/p3-stockage-ressources.md)

## Partie 4 – Configuration avancée

- GRUB : `GRUB_TIMEOUT=2` dans `/etc/default/grub` puis **`update-grub`**.
- Swap de 1 Go dans l'espace libre : `fdisk` (type **82**) → `partprobe` → `mkswap` → `swapon` → ligne **UUID** dans `/etc/fstab`.
- Mises à jour : `apt update && apt upgrade` · vérifier avec `apt list --upgradable`.
- Windows : **Bureau à distance** activé avec **NLA**, binôme autorisé, port **3389** (`netstat -an | findstr 3389`).

[:octicons-arrow-right-24: Voir le module](../cours/msp-systemes-clients/p4-configuration-avancee.md)

## Partie 5 – Installation d'applications

- **7-Zip silencieux** : `msiexec /i 7z….msi /qn` (aucune fenêtre sauf l'UAC).
- Client RDP sous Debian qui gère **NLA** : **Remmina** (+ `remmina-plugin-rdp`), pas Vinagre ni freerdp.
- **Webmin** : administration de Debian par interface web, sur le port **10000** (`https://IP:10000`).

| Commande | Rôle |
|---|---|
| `/i` | installer |
| `/qn` | **aucune interface** (silencieux) |
| `/norestart` | pas de redémarrage |
| `/l*v fichier` | journal détaillé de l'installation |
| `-Wait` | attendre la fin avant de rendre la main |

[:octicons-arrow-right-24: Voir le module](../cours/msp-systemes-clients/p5-installation-applications.md)

## Partie 6 – Sauvegarde et restauration

- Debian : script **tar** (`/home` + `/services`) planifié par **cron** à **12h30** (`30 12 * * *`), copie vers le Debian du binôme avec **scp**.
- Windows : nouveau disque de **60 Go** (`Initialize-Disk`, `New-Partition`, `Format-Volume`).
- **Image système** : `wbadmin start backup -backupTarget:G: -include:C: -allCritical -quiet`.
- Sauvegarde planifiée du dossier Support_Info vers le partage du binôme à **12h45**.
- Points de restauration sur C: limités à **8 %** : `vssadmin resize shadowstorage /for=C: /on=C: /maxsize=8%`.

| Commande | Rôle |
|---|---|
| `-backupTarget:G:` | destination |
| `-include:C:` | volume à sauvegarder |
| `-allCritical` | tous les volumes nécessaires au démarrage (image système complète) |
| `-quiet` | sans confirmation |

[:octicons-arrow-right-24: Voir le module](../cours/msp-systemes-clients/p6-sauvegarde-restauration.md)

## Partie 7 – Pour aller plus loin

- `/var/log` sur **LOGS** : arrêter rsyslog, `cp -a` vers la nouvelle partition, ligne **UUID** xfs dans fstab, `mount -a`, relancer rsyslog.
- Partage Windows monté sous Debian en **CIFS** avec un fichier d'identifiants (`chmod 600`) et **`vers=3.0`**.
- Fichier d'échange Windows déplacé sur le 2e disque, **taille gérée par le système** (`sysdm.cpl`).
- **LVM** sur `/opt` : `pvcreate` → `vgcreate` → `lvcreate -L 32G` → `mkfs.ext4` → fstab.
- Excel : `SOMME`, `MOYENNE`, `MAX`, `MIN`, `NB` et `SI` + `ET` pour l'appréciation.

| Commande | Rôle |
|---|---|
| `credentials=` | fichier avec identifiant / mot de passe (pas en clair dans fstab) |
| `vers=3.0` | version du protocole SMB acceptée par Windows |
| `_netdev` | attendre le réseau avant de monter |

[:octicons-arrow-right-24: Voir le module](../cours/msp-systemes-clients/p7-pour-aller-plus-loin.md)
