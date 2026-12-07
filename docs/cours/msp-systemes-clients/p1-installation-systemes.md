---
tags:
  - "Mise en situation professionnelle : systèmes clients"
---

# Partie 1 – Installation des systèmes

!!! abstract "En bref"
    - 2 VM sous **VMware Workstation**, carte réseau en **Bridged**.
    - Windows : CPU/RAM selon les recommandations Microsoft, disque 1 + disque additionnel de 40 Go.
    - Debian : 1 vCPU, 2 Go, 20 Go + 40 Go, **partitionnement manuel** en laissant de l'espace libre.
    - Faire un **schéma réseau** + un **tableau récapitulatif** (logins, noms, IP, CPU, RAM), puis tester les **ping**.

## Ce qui était demandé

- Reproduire le **schéma** de la maquette avec l'adressage IP (draw.io, Visio…).
- Faire un **tableau** de toutes les infos de configuration (login/mot de passe, noms, IP, processeurs, mémoire).
- Windows Pro sur le 1er disque, nommage et IP comme demandé, **Windows Update empêché** de joindre les serveurs Microsoft.
- Debian depuis l'ISO **DVD**, avec environnement graphique, dépôt **ftp.fr.debian.org**, paquets par défaut.
- Tester la connectivité **entre ses systèmes** et **avec ceux du binôme**.

### Partitionnement Debian demandé

| Point de montage | Taille | Système de fichiers |
|---|---|---|
| `/` | 17 Go | ext4 (par défaut) |
| `/boot` | 512 Mo | ext4 |
| swap | 256 Mo | swap |
| `/home` | 1 Go | ext4 |
| *espace libre* | le reste | à exploiter plus tard (partie 4 : swap de 1 Go) |

## Ma procédure

### Les VM

| Matériel | Windows 11 | Debian 12 |
|---|---|---|
| Mémoire | 4 Go | 2 Go |
| Processeurs | 2 | 1 |
| Disque 1 | 64 Go (NVMe) | 20 Go (SCSI) |
| Disque 2 | 40 Go (NVMe) | 40 Go (SCSI) |
| Réseau | Bridged | Bridged |
| Divers | TPM (obligatoire pour Windows 11) | |

### Partitionnement obtenu sur Debian (`sda`)

| N° | Type | Taille | Système | Montage |
|---|---|---|---|---|
| 1 | primaire | 510 Mo | ext4 | `/boot` (amorçable) |
| 2 | primaire | 17 Go | ext4 | `/` |
| 5 | logique | 255 Mo | swap | swap |
| 6 | logique | 1 Go | ext4 | `/home` |
| | | 2,7 Go | | **espace libre** |

### Tests de connectivité

```bash
ping 10.107.200.89      # depuis Debian vers Windows
```
```bat
ping 10.107.200.90      :: depuis Windows vers Debian
```

## Captures de mon dossier

??? example "Voir les captures (3)"

    **VM Windows 11**

    ![VM Windows 11](captures/img002.png){ loading=lazy }

    **VM Debian 12**

    ![VM Debian 12](captures/img003.png){ loading=lazy }

    **Partitionnement Debian**

    ![Partitionnement Debian](captures/img004.png){ loading=lazy }

## Exercices

**Exercice 1** : crée une VM Debian « Deb12-XX » : 1 vCPU, 2 Go de RAM, 2 disques (20 Go et 40 Go), réseau en Bridged.

??? success "Correction"
    VMware → *Create a New Virtual Machine* → *Custom* → ISO Debian DVD → 1 processeur, 2048 Mo, *Use bridged networking*, disque 20 Go.
    Puis *VM > Settings > Add > Hard Disk* → 40 Go.

**Exercice 2** : à l'installation de Debian, fais le partitionnement manuel du tableau ci-dessus. Pourquoi faut-il **laisser de l'espace libre** ?

??? success "Correction"
    Partitionnement **manuel** : `/boot` 512 Mo primaire, `/` 17 Go primaire, swap 256 Mo logique, `/home` 1 Go logique, le reste reste **libre**.
    L'espace libre servira plus tard (partie 4) pour créer une nouvelle swap de 1 Go sans réinstaller.

**Exercice 3** : vérifie ensuite le partitionnement en ligne de commande.

??? success "Correction"
    ```bash
    lsblk
    fdisk -l /dev/sda
    ```

**Exercice 4** : quelles infos doit contenir le tableau récapitulatif ?

??? success "Correction"
    Login / mot de passe, nom des machines, adresses IP, processeurs, mémoire (et tout ce qui sert : disques, système…).

**Exercice 5** : teste la connectivité entre tes deux machines, puis avec celles de ton binôme.

??? success "Correction"
    `ping <IP>` dans les deux sens, depuis chaque machine (Debian → Windows, Windows → Debian, puis vers les VM du binôme).
