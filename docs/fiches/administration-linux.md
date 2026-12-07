---
tags:
  - Fiche mémo
---

# Fiche mémo – Administration d'une distribution GNU/Linux

<div class="fiche-actions" markdown="0"><button class="exo-btn" onclick="window.print()">🖨 Imprimer / PDF</button></div>

!!! info "Fiche générée automatiquement"
    Les « En bref » et les commandes de chaque module de ce cours, rien de plus.

## Module 1 – Présentation de Debian GNU/Linux

- Syntaxe des commandes : `commande [option] <argument>` (ex. `ls -l /home/user01`).
- 3 branches principales : **stable** (production, recommandée), **testing** (future stable), **unstable** (en constante évolution).
- Sous-branches : **oldstable** et **oldoldstable**.

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m01-presentation-debian.md)

## Module 2 – Installation d'une distribution Debian

- Installation depuis un **CD-ROM** ou une **clé USB** (préparée avec Ventoy, balenaEtcher, Rufus, UNetbootin).
- Parc de machines : **FAI** (installation sans intervention), CD personnalisé pré-configuré, outils de **clonage** (FOG, Symantec Ghost, Acronis True Image…).
- Minimum **2 partitions** : la racine **`/`** et le **swap**.
- Swap selon la RAM : 512 Mo → 768 Mo · 1 Go → 1 Go · 2 Go et plus → 2 Go.

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m02-installation-debian.md)

## Module 3 – Démarrage d'une distribution Debian

- Démarrage : **BIOS → MBR → GRUB2 → noyau → systemd → cible**.
- GRUB : on ne modifie **jamais** `/boot/grub/grub.cfg` directement, on passe par `/etc/default/grub` ou `/etc/grub.d/` puis `update-grub`.
- systemd = PID 1, gère services et cibles avec **`systemctl`**.
- Arrêt / redémarrage : `shutdown -h now`, `shutdown -r now` (ou `reboot`), `shutdown -c` pour annuler.

| Commande | Rôle |
|---|---|
| `/boot/grub/grub.cfg` | Configuration **générée** de GRUB |
| `/etc/default/grub` | Paramètres généraux de GRUB |
| `/etc/grub.d/` | Scripts de configuration |
| `vmlinuz` | Image principale du noyau |
| `initrd.img` | Contient des éléments nécessaires au démarrage, notamment des pilotes et configurations spécifiques au matériel |
| `root=` | Indique où se trouve la racine du système `/` |
| `ro` | Monte la racine en lecture seule |
| `quiet` | Réduit les messages affichés au démarrage |
| `poweroff.target` | Arrêter le système |
| `rescue.target` | Mode maintenance |
| `multi-user.target` | Mode console, multi-utilisateur |
| `graphical.target` | Mode graphique |
| `reboot.target` | Redémarrer le système |
| `systemctl status cron.service` | Voir l'état |
| `systemctl start cron.service` | Démarrer |
| `systemctl stop cron.service` | Arrêter |
| `systemctl restart cron.service` | Redémarrer |
| `systemctl enable cron.service` | Activer au démarrage |
| `systemctl disable cron.service` | Désactiver au démarrage |
| `systemctl list-units` | Lister les unités |
| `systemctl list-units --all` | Afficher toutes les unités, même inactives |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m03-demarrage-debian.md)

## Module 4 – Debian en mode maintenance

- Le mode maintenance permet d'intervenir sous Linux quand le système rencontre un problème.
- **Méthode 1** (GRUB, avec mot de passe root) : `e` → remplacer `quiet` par **`single`** → `Ctrl+X` / `F10` → mot de passe root.
- **Méthode 2** (GRUB, sans mot de passe) : `e` → ajouter **`init=/bin/bash`** → `mount -o remount,rw /` → `sync`.
- **Méthode 3** : le mode maintenance du **CD d'installation** Debian.
- Attention : le clavier est par défaut en **QWERTY**.

| Commande | Rôle |
|---|---|
| `mount` | Gérer le montage des systèmes de fichiers |
| `-o` | Indiquer des options |
| `remount` | Remonter un système de fichiers déjà monté |
| `rw` | Lecture et écriture |
| `/` | Racine du système |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m04-mode-maintenance.md)

## Module 5 – Gestion du réseau

- Pour communiquer : **adresse IP + masque + passerelle + DNS**.
- Consulter : `ip a` (adresses), `ip r` (passerelle), `/etc/resolv.conf` (DNS).
- Sans interface graphique : **`/etc/network/interfaces`** (`inet dhcp` ou `inet static`) + **`/etc/resolv.conf`** (`nameserver`).
- Avec interface graphique : **NetworkManager** (`systemctl restart NetworkManager`).

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m05-gestion-reseau.md)

## Module 6 – Gestion des paquets logiciels

- Branches : stable, testing, unstable (**Sid**), oldstable (R-1), oldoldstable (R-2), experimental.
- Dépôts configurés dans **`/etc/apt/sources.list`** (+ dossier `/etc/apt/sources.list.d`).
- Ligne de dépôt : `deb http://ftp.fr.debian.org/debian/ bookworm main contrib` → type, adresse, branche, sections.
- APT : `apt update`, `upgrade`, `full-upgrade`, `install`, `remove`, `purge`, `clean`, `search`, `show`.
- `dpkg -l` / `-L` / `-S` · logs : `/var/log/apt/history.log` et `/var/log/dpkg.log`.
- Depuis les sources : `./configure` → `make` → `make install` (seule la dernière étape en root).

| Commande | Rôle |
|---|---|
| `deb` | Paquet binaire |
| `deb-src` | Paquet source |
| `http://...` | Adresse du dépôt |
| `bookworm` | Branche ou version Debian |
| `main` | Paquets libres standards |
| `contrib` | Paquets libres dépendant de paquets non libres |
| `non-free` | Paquets sous licence non libre |
| `apt update` | Actualiser la liste des paquets disponibles |
| `apt upgrade` | Mettre à jour les paquets **sans suppression** |
| `apt full-upgrade` | Mise à jour complète, **avec suppression éventuelle** |
| `apt install paquet` | Installer un paquet |
| `apt remove paquet` | Désinstaller un paquet |
| `apt purge paquet` | Désinstaller avec suppression de la configuration |
| `apt clean` | Nettoyer les fichiers téléchargés |
| `apt search expression` | Rechercher un paquet |
| `apt show paquet` | Afficher les informations d'un paquet |
| `dpkg -l "*ftp*"` | Lister les paquets contenant « ftp » |
| `dpkg -L telnet` | Lister les fichiers installés par un paquet |
| `dpkg -S /usr/bin/scp` | Trouver le paquet à l'origine d'un fichier |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m06-gestion-paquets.md)

## Module 7 – Gestion des espaces de stockage

- **MBR** : ancienne norme, 4 partitions principales max, limite 2,2 To. **GPT** : remplace le MBR, 128 partitions, pas de partition étendue, limite théorique 9,4 Zo.
- Disques : `/dev/sda`, `/dev/sdb`… · partitions 1 à 4 = principales/étendue, logiques à partir de **5**.
- **`fdisk`** : `fdisk -l /dev/sda` (afficher), `fdisk /dev/sdb` (menu interactif).
- Menu fdisk : `m` aide, `n` nouvelle, `p` afficher, `t` type, `w` enregistrer et quitter, `q` quitter sans enregistrer.
- Types (hexadécimal) : `82` swap, `83` Linux, `8e` Linux LVM, `7` HPFS/NTFS/exFAT, `5` étendue.

| Commande | Rôle |
|---|---|
| `/dev/sda` | Premier disque détecté |
| `/dev/sdb` | Deuxième disque détecté |
| `/dev/sdc` | Troisième disque détecté |
| `/dev/sdb` | Disque entier |
| `/dev/sdb1` | 1re partition principale |
| `/dev/sdb5` | 1re partition logique |
| `m` | Afficher l'aide |
| `n` | Ajouter une nouvelle partition |
| `p` | Afficher la table des partitions |
| `t` | Modifier le type d'une partition |
| `w` | Enregistrer les modifications et quitter |
| `q` | Quitter sans enregistrer |
| `82` | Partition d'échange swap |
| `83` | Linux |
| `8e` | Linux LVM |
| `7` | HPFS/NTFS/exFAT |
| `5` | Étendue |
| `w` | Enregistrer et quitter fdisk |
| `q` | Quitter sans enregistrer |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m07-espaces-stockage.md)

## Module 8 – Gestion avancée des espaces de stockage – LVM

- LVM = gérer le stockage de manière plus souple : **PV → VG → LV → système de fichiers**.
- Préparer : type de partition **`8e`** (Linux LVM) dans fdisk.
- Créer : `pvcreate` → `vgcreate` → `lvcreate -n nom -L taille vg`.
- Modifier : `vgextend` (ajouter un PV), `lvextend -r -L` (agrandir), `lvreduce` (réduire, **risqué**), `resize2fs` (ext).
- Afficher : `pvs`/`vgs`/`lvs` (résumé), `pvdisplay`/`vgdisplay`/`lvdisplay` (détaillé) · shell dédié : `lvm`.

| Commande | Rôle |
|---|---|
| `-n` | Nom du volume logique |
| `-L` | Taille du volume logique |
| `-L` | Définit la taille |
| `+512M` | Ajoute 512 Mo à la taille actuelle |
| `1G` | Définit la taille totale à 1 Go |
| `-r` | Redimensionne automatiquement le système de fichiers |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m08-lvm.md)

## Module 9 – Gestion des espaces de stockage – File System

- Un système de fichiers (FS) organise les données en **blocs de 4 Ko** par défaut : superbloc, inodes, blocs de données…
- L'**inode** contient les infos d'un fichier (type, droits, UID/GID, taille, dates…) mais **pas son nom**.
- Famille EXT : ext2 (sans journal), ext3 (journalisation), **ext4** (défaut sur Debian 10).
- Créer : `mkfs.ext4` · modifier : `tune2fs`, `resize2fs` · vérifier : `fsck.ext4`.
- Infos : `blkid`, `lsblk -f`, `findmnt` · monter : `mount -t ext4 /dev/sdc1 /mnt` · démonter : `umount` · auto : `/etc/fstab` (tester avec `mount /srv/data`).
- Espace disque : `df -h` (systèmes de fichiers montés), `du -hs /etc` (taille d'un répertoire).

| Commande | Rôle |
|---|---|
| `atime` | Dernier accès au fichier |
| `ctime` | Dernière modification des informations de l'inode |
| `mtime` | Dernière modification des données du fichier |
| `mkfs.ext4 /dev/sda2` | Crée un système de fichiers ext4 sur `/dev/sda2` |
| `mkfs.ext4 /dev/vggroup1/lv1` | Crée un système de fichiers ext4 sur un volume logique |
| `mkfs.ntfs /dev/sde1` | Crée un système de fichiers NTFS (nécessite le paquet `ntfs-3g`) |
| `-L` | Modifier l'étiquette du système de fichiers |
| `-l` | Afficher les informations du superbloc |
| `-i` | Modifier l'intervalle entre deux vérifications |
| `-c` | Modifier le nombre maximum de montages avant vérification |
| `blkid` | Affiche les informations des périphériques formatés |
| `lsblk` | Affiche les périphériques sous forme d'arborescence |
| `findmnt` | Affiche les systèmes de fichiers montés |
| `lsblk -f` | Affiche les disques, partitions et volumes logiques sous forme d'arborescence |
| `findmnt /dev/sdc1` | Cibler un périphérique |
| `-t` | Définir le type de système de fichiers |
| `-o` | Définir des options de montage |
| `sync` / `async` | Désactiver / activer la mise en tampon en RAM |
| `exec` / `noexec` | Autoriser / interdire l'exécution de fichiers |
| `ro` / `rw` | Lecture seule / lecture-écriture |
| `suid` / `nosuid` | Activer / désactiver l'interprétation du SUID |
| `remount` | Modifier les options sans démonter |
| `file system` | Périphérique ou système de fichiers à monter |
| `mount point` | Répertoire où monter le système de fichiers |
| `type` | Type de système de fichiers (ext4, ext2…) |
| `options` | Options de montage |
| `dump` | Paramètre de configuration de la commande `dump` |
| `pass` | Vérification du système de fichiers au démarrage |
| `0` | Pas de vérification |
| `1` | Vérification de la partition racine `/` |
| `2` | Vérification des autres systèmes de fichiers |
| `-h` | Affichage lisible (K, M, G…) |
| `-i` | Afficher les informations sur les inodes |
| `-h` | Affichage lisible (K, M, G…) |
| `-s` | Affiche uniquement la taille du répertoire indiqué |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m09-systemes-fichiers.md)

## Module 10 – Gestion des utilisateurs et des groupes

- Chaque utilisateur a un **UID** et un **GID** (groupe principal) · root = 0, daemon = 1 à 999, utilisateurs = 1000 et plus.
- Groupes : `/etc/group` et `/etc/gshadow` · commandes `groupadd`, `groupmod`, `groupdel`, `gpasswd`.
- Utilisateurs : `/etc/passwd` (7 champs) et `/etc/shadow` (9 champs, hash du mot de passe) · commandes `useradd`, `usermod` (`-aG` pour ajouter un groupe !), `userdel`, `passwd`, `chfn`, `chsh`.
- Changer d'identité : `su - jmartin` · élévation de privilèges : `sudo` (autorisations dans `/etc/sudoers`).

| Commande | Rôle |
|---|---|
| `nomgroupe` | Nom du groupe |
| `passechiffré` | Généralement `x` : mot de passe stocké dans `/etc/gshadow` |
| `GID` | Identifiant du groupe |
| `membres` | Membres secondaires du groupe, séparés par des virgules |
| `-g` | Définir le GID du groupe |
| `-g` | Modifier le GID |
| `-n` | Modifier le nom |
| `groupmod -n reseau informatique` | Renomme `informatique` en `reseau` |
| `groupmod -g 1600 reseau` | Modifie son GID en 1600 |
| `-a` | Ajouter un utilisateur au groupe |
| `-d` | Supprimer un utilisateur du groupe |
| `chfn` | Modifier les informations personnelles |
| `chsh` | Modifier le shell de connexion |
| `$1$` | MD5 |
| `$2a$` | Blowfish |
| `$2$` | Blowfish (variante) |
| `$5$` | SHA-256 |
| `$6$` | SHA-512 |
| `-m` | Créer le répertoire personnel |
| `-d` | Définir le chemin du répertoire personnel |
| `-u` | Définir l'UID |
| `-g` | Définir le groupe principal |
| `-G` | Définir les groupes secondaires |
| `-s` | Définir le shell |
| `-r` | Créer un utilisateur système |
| `-d` | Modifier le répertoire personnel |
| `-m` | Déplacer le contenu de l'ancien répertoire vers le nouveau (avec `-d`) |
| `-e` | Définir la date d'expiration du compte |
| `-f` | Définir le délai d'inactivité après expiration du mot de passe |
| `-g` | Modifier le groupe principal |
| `-G` | Définir les groupes secondaires |
| `-a` | Ajouter des groupes sans supprimer les anciens (avec `-G`) |
| `-s` | Modifier le shell |
| `-L` | Verrouiller le mot de passe |
| `-U` | Déverrouiller le mot de passe |
| `usermod -d /home/jean -m jmartin` | Change le répertoire personnel et déplace son contenu |
| `usermod -g informatique jmartin` | Change son groupe principal |
| `usermod -aG sudo jmartin` | Ajoute `jmartin` au groupe `sudo` sans supprimer ses autres groupes secondaires |
| `usermod -s /bin/sh jmartin` | Change son shell |
| `usermod -L jmartin` | Verrouille son mot de passe |
| `usermod -U jmartin` | Déverrouille son mot de passe |
| `-r` | Supprimer également le répertoire personnel et son contenu |
| `-e` | Forcer le changement du mot de passe à la prochaine connexion |
| `-l` | Verrouiller le mot de passe |
| `-u` | Déverrouiller le mot de passe |
| `-` ou `-l` | Effectuer un changement complet d'identité |
| `-s` | Choisir le shell à utiliser |
| `-c` | Exécuter une commande sous l'identité de l'utilisateur |
| `sudo apt update` | Exécute `apt update` avec les privilèges admin |
| `sudo -i` | Ouvre une session admin complète |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m10-utilisateurs-groupes.md)

## Module 11 – Droits sur les fichiers et répertoires

- 3 catégories : **u** (propriétaire), **g** (groupe), **o** (autres), **a** (tous) · 3 droits : **r** = 4, **w** = 2, **x** = 1.
- Octal : on additionne → `rwxr-x---` = **750** · voir les droits : `ls -ld`.
- `chmod` (droits), `chown user:group` (propriétaires), `-R` = récursif.
- **umask** (0022 sur Debian) : fichiers 666 − 022 = **644**, répertoires 777 − 022 = **755**.
- Droits spéciaux : **setUID** (4, `s`), **setGID** (2, `s`), **sticky bit** (1, `t`) · ex. `chmod 2770 dossier`.

| Commande | Rôle |
|---|---|
| `u` (user) | Utilisateur propriétaire |
| `g` (group) | Groupe propriétaire |
| `o` (other) | Les autres utilisateurs |
| `a` (all) | Tout le monde |
| `r` (read) | 4 |
| `w` (write) | 2 |
| `x` (execute) | 1 |
| `rwx` | 4 + 2 + 1 |
| `rw-` | 4 + 2 |
| `r-x` | 4 + 1 |
| `r--` | 4 |
| `---` | 0 |
| `d` | Répertoire |
| `rwx` | Droits du propriétaire |
| `r-x` | Droits du groupe |
| `r-x` | Droits des autres |
| `+` | Ajouter des droits |
| `-` | Retirer des droits |
| `=` | Remplacer les droits |
| `-R` | Récursif (dossier + contenu) |
| `chown penthium:users /data` | Le propriétaire devient `penthium` et le groupe devient `users` |
| `chown -R :users /data/commun` | Change uniquement le groupe en `users`, sur le dossier et son contenu |
| `-R` | Récursif |
| `user:group` | Modifie utilisateur + groupe |
| `:group` | Modifie uniquement le groupe |
| `umask` | Afficher l'umask |
| `umask 0007` | Modifier l'umask |
| `chmod u+s fichier` | Ajouter setUID |
| `chmod g+s dossier` | Ajouter setGID |
| `chmod o+t dossier` | Ajouter sticky bit |
| `chmod u-s fichier` | Retirer setUID |
| `chmod g-s dossier` | Retirer setGID |
| `chmod o-t dossier` | Retirer sticky bit |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m11-droits.md)

## Module 12 – Maintenance d'un système en production

- **journald** (service systemd) enregistre les événements → `journalctl` (`-f`, `-u`, `-p`, `_PID=`).
- **rsyslog** conserve les journaux dans des fichiers (`/etc/rsyslog.conf`) : `facility.priorité  fichier`.
- **cron** planifie les tâches : `crontab -e` (utilisateur) ou `/etc/crontab` (système, + colonne utilisateur) · **anacron** rattrape les tâches manquées.
- Taille des logs : `/etc/systemd/journald.conf` (`Storage=`, `SystemMaxUse=`, `SystemMaxFileSize=`) et **logrotate**.
- Infos système : `uname -a`, `lscpu`, `lsblk`, `df`, `du -sh` · performances : `top`, `htop`, `glances`.

| Commande | Rôle |
|---|---|
| `systemctl status sshd.service` | État du service + ses derniers logs |
| `journalctl` | Journaux complets |
| `journalctl -f` | Logs en temps réel |
| `journalctl -u cron` | Logs d'un service |
| `journalctl _PID=1` | Logs d'un processus (par PID) |
| `journalctl /usr/sbin/sshd` | Logs d'un programme |
| `journalctl -p err` | Logs d'un niveau de priorité |
| `emerg` | Urgence, système inutilisable |
| `alert` | Intervention immédiate nécessaire |
| `crit` | Erreur de fonctionnement critique |
| `err` | Erreur |
| `warning` | Avertissement |
| `notice` | Événement normal à signaler |
| `info` | Information |
| `debug` | Débogage |
| `auth` | Sécurité / authentification (SSH…) |
| `authpriv` | Contrôle d'accès |
| `daemon` | Processus système et applications |
| `kern` | Noyau |
| `mail` | Messagerie |
| `user` | Facility par défaut |
| `local0` à `local7` | Messages de différents programmes |
| `*` | Toutes |
| `none` | Aucune |
| `,` | Liste |
| `-` | Intervalle |
| `*` | Toutes les valeurs |
| `/` | Répétition |
| `Storage=` | Mode de stockage |
| `SystemMaxUse=` | Taille max utilisée |
| `SystemMaxFileSize=` | Taille max de chaque fichier |
| `daily` | Rotation quotidienne |
| `compress` | Compresser les anciens logs |
| `delaycompress` | Reporter la compression (à la rotation suivante) |
| `rotate 366` | Conserver 366 rotations |
| `create 640` | Créer le nouveau fichier avec les droits 640 |
| `cat /etc/debian_version` | Version de Debian |
| `uname -a` | Noyau et architecture |
| `lscpu` | Processeur |
| `lspci` | Matériels PCI |
| `lsusb` | Périphériques USB |
| `fdisk -l` | Partitions |
| `pvs` / `vgs` / `lvs` | PV / VG / LV (LVM) |
| `lsblk` | Disques |
| `blkid` | Systèmes de fichiers |
| `findmnt` | Montages |
| `df` | Espace disponible |
| `du -sh /root` | Taille totale d'un répertoire |
| `ls -lh fichier` | Infos détaillées |
| `file /bin/bash` | Nature / type d'un fichier |
| `lsof /root` | Fichiers ouverts dans un répertoire |
| `top` | Surveillance en temps réel |
| `htop` | Version interactive (à installer) |
| `glances` | Outil de surveillance (à installer) |

[:octicons-arrow-right-24: Voir le module](../cours/administration-linux/m12-maintenance-production.md)
