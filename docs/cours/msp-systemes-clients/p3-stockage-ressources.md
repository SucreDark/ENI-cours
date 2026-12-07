---
tags:
  - "Mise en situation professionnelle : systèmes clients"
---

# Partie 3 – Stockage et ressources

!!! abstract "En bref"
    - Windows : **DISKPART** → `convert mbr`, `create partition primary size=…`, `assign letter=`, `format fs=ntfs label=… quick`.
    - Debian : 3 partitions sur `sdb` (PROFILS ext4, DATA ext4, LOGS **xfs**) · étiquettes `e2label` / `xfs_admin -L`.
    - `/home` remplacé par **PROFILS**, **DATA** monté sur `/services` · setGID (`chmod 2775` / `2770`) pour que les fichiers héritent du groupe.
    - Partage **caché** = nom finissant par **`$`** · `New-SmbShare` · lecteur réseau **U:**.
    - Imprimante HP partagée + **pool** de 2 Xerox (19h–3h, compta seulement), 2 files avec **priorité**, spouleur déplacé.

## Ce qui était demandé

- **Windows** : avec **DISKPART**, sur le 2e disque, table **MBR**, une partition **DATA** de **15 Go** en **D:**.
- **Debian** : 3 partitions principales sur le 2e disque : **PROFILS** (ext4, 15 Go), **DATA** (ext4, 15 Go), **LOGS** (xfs, le reste).
- Remplacer **définitivement** `/home` par **PROFILS** (les utilisateurs gardent leurs données).
- **DATA** monté automatiquement sur **/services**, un dossier par service, nouveaux fichiers appartenant au groupe **documentation**, chaque dossier accessible en lecture/écriture **seulement à son groupe**.
- **Windows** : `D:\données\Commerciaux` (seulement les commerciaux) et `D:\Support_Info` (seulement les informaticiens).
- Partager **Support_Info** en **caché**, garder la commande PowerShell équivalente dans un **.ps1**, lister les partages en cmd.
- Le binôme monte un lecteur **U:** vers ce partage, **automatiquement à l'ouverture de session** (2 méthodes), puis crée un fichier pour tester l'écriture.
- **Imprimantes** : HP LaserJet M9050 MFP partagée, puis pool de 2 Xerox, 2 files d'attente, spouleur sur D:.

### Calcul des IP des imprimantes

`10101000` en binaire = 128 + 32 + 8 = **168** · `10101001` = **169**.

| Imprimante | Règle | IP |
|---|---|---|
| HP | 2 premiers octets + dernier octet du Windows (10.107.x.**89**), 3e = 168 | **10.107.168.89** |
| Xerox 1 | 2 premiers octets + dernier octet du Debian (10.107.x.**90**), 3e = 168 | **10.107.168.90** |
| Xerox 2 | idem, 3e = 169 | **10.107.169.90** |

## Ma procédure – partitions

### Windows : DISKPART

```
diskpart
list disk
select disk 1
convert mbr
create partition primary size=15000
list partition
select partition 1
assign letter=E
format fs=ntfs label="DATA" quick
exit
```

!!! note "Lettre E: au lieu de D:"
    `assign letter=D` → *la lettre de lecteur spécifiée n'est pas libre* : **D:** était déjà prise par le lecteur DVD. J'ai donc utilisé **E:** (dans toute la suite, « D: » de l'énoncé = E: chez moi).
    `size=` est en Mo : `15000` donne 14 Go affichés ; pour 15 Go pile il faut `size=15360`.

### Debian : PROFILS, DATA, LOGS

```bash
fdisk /dev/sdb            # n → p → 1 → +15G, n → p → 2 → +15G, n → p → 3 → (reste), w
mkfs.ext4 /dev/sdb1
mkfs.ext4 /dev/sdb2
apt install xfsprogs      # xfs n'est pas installé par défaut
mkfs.xfs /dev/sdb3

e2label /dev/sdb1 PROFILS
e2label /dev/sdb2 DATA
xfs_admin -L LOGS /dev/sdb3
lsblk -f                  # vérifier systèmes de fichiers et étiquettes
```

### /home sur PROFILS

!!! info "Snapshot"
    Faire un **snapshot machine éteinte** avant.

```bash
mount /dev/sdb1 /mnt
cp -a /home/. /mnt/       # copier les profils en gardant droits et propriétaires
umount /mnt
vim /etc/fstab            # remplacer la ligne de /home
```
```
LABEL=PROFILS   /home   ext4   defaults   0   2
```
```bash
systemctl daemon-reload
mount -a
df -h /home               # /dev/sdb1   15G   /home
```

Test : se connecter avec un utilisateur et vérifier qu'il retrouve ses fichiers.

### /services sur DATA

```bash
mkdir /services
vim /etc/fstab
```
```
LABEL=DATA   /services   ext4   defaults   0   2
```
```bash
mount /services
df -h /services

groupadd grp_documentation
chgrp grp_documentation /services
chmod 2775 /services          # setGID : les nouveaux fichiers appartiennent au groupe
cd /services
mkdir commercial comptabilite direction informatique logistique
chgrp grp_commercial commercial
chgrp grp_comptabilite comptabilite
chgrp grp_direction direction
chgrp grp_informatique informatique
chgrp grp_logistique logistique
chmod 2770 commercial comptabilite direction informatique logistique
ls -ld /services /services/*
```

Résultat :

```
drwxrwsr-x  root grp_documentation  /services
drwxrws---  root grp_commercial     /services/commercial
drwxrws---  root grp_comptabilite   /services/comptabilite
...
```

!!! note "Mes lignes fstab"
    Mon dossier montre le résultat (`mount /services`, `df -h /home`) mais pas les lignes de `/etc/fstab` ni la copie de `/home` : celles ci-dessus sont la méthode type.

## Ma procédure – dossiers et partage Windows

### Droits NTFS

`E:\commerciaux` → Propriétés → **Sécurité** → *Avancé* → **désactiver l'héritage** → garder seulement **Système**, **Administrateurs** et **grp_commercial**.
Même chose pour `E:\Support_Info` avec **grp_informatique**.

### Partage caché

Fichier `acces support_info.ps1` :

```powershell
New-SmbShare -Name "support_info$" -Path "E:\Support_Info" -FullAccess "Administrateurs"
```

Lister les partages en cmd :

```bat
net share
```

### Lecteur U: chez le binôme (2 méthodes)

=== "Explorateur"

    Ce PC → *Connecter un lecteur réseau* → **U:** → `\\WIN11-XX\support_info$` → cocher **Se reconnecter lors de la connexion**.

=== "Commande"

    ```bat
    net use U: \\WIN11-XX\support_info$ /persistent:yes
    ```

Test : le binôme crée un fichier `coucou.txt` dans **U:**.

## Ma procédure – imprimantes

### HP LaserJet M9050 MFP (partagée)

1. Extraire le pilote `upd-pcl6-x64-7.0.0.24832.exe` (WinZip Self-Extractor → *Unzip*).
2. *Ajouter une imprimante* → **Ajouter une imprimante locale ou réseau avec des paramètres manuels**.
3. *Créer un nouveau port* → **Standard TCP/IP Port** → **10.107.168.89**.
4. *Disque fourni* → **HP Universal Printing PCL 6 (v7.0.0)**.
5. Propriétés → **Partage** : partager l'imprimante.
6. **Sécurité** :

| Qui | Droit |
|---|---|
| Tout le monde | Imprimer |
| grp_comptabilite | Gestion des documents (supprimer les impressions bloquées) |
| grp_informatique | Gérer cette imprimante (contrôle total) |

Chez le binôme : *Sélectionner une imprimante partagée par nom* → `\\win11-XX\HP Universal Printing PCL 6 (v7.0.0)` → **Définir par défaut**.

### Pool Xerox

1. Pilote `XCC70_5.523.0.0_PrintSetup.exe` → **Xerox Color C60 V4 PCL6**.
2. Ports TCP/IP **10.107.168.90** et **10.107.169.90**.
3. Propriétés → **Ports** → cocher les 2 ports + **Activer le pool d'imprimante**.
4. **Avancé** → *Disponible de* **19:00** à **03:00**.
5. **Sécurité** : retirer *Tout le monde*, **grp_comptabilite** = Imprimer, **grp_informatique** = contrôle total.

```powershell
Get-Printer | Select Name, PortName
# Xerox Color C60 V4 PCL6   10.107.168.90,10.107.169.90
```

### 2 files d'attente (priorité aux directeurs)

Une 2e imprimante sur les **mêmes ports** et le même pilote :

```powershell
Add-Printer -Name "Xerox Direction" -DriverName "Color C60 V4 PCL6" -PortName "10.107.168.90"
```

Puis cocher le 2e port + pool, et dans **Avancé** :

| File | Priorité | Qui peut imprimer |
|---|---|---|
| Xerox Direction | **99** (la plus haute) | grp_direction |
| Xerox Color C60 V4 PCL6 | 1 | grp_comptabilite |

### Déplacer le spouleur

*Imprimantes et scanners* → **Propriétés du serveur d'impression** → **Avancé** → *Dossier du spouleur* : `E:\Imprimante`.

## Captures de mon dossier

??? example "Voir les captures (33)"

    **DISKPART**

    ![DISKPART](captures/img029.png){ loading=lazy }

    **Formatage DATA**

    ![Formatage DATA](captures/img030.png){ loading=lazy }

    **Étiquettes ext4**

    ![Étiquettes ext4](captures/img031.png){ loading=lazy }

    **Étiquette xfs**

    ![Étiquette xfs](captures/img032.png){ loading=lazy }

    **lsblk -f**

    ![lsblk -f](captures/img033.png){ loading=lazy }

    **/services monté**

    ![/services monté](captures/img035.png){ loading=lazy }

    **Droits des dossiers de service**

    ![Droits des dossiers de service](captures/img036.png){ loading=lazy }

    **Partage caché en .ps1**

    ![Partage caché en .ps1](captures/img038.png){ loading=lazy }

    **Lecteur U: chez le binôme**

    ![Lecteur U: chez le binôme](captures/img039.png){ loading=lazy }

    **Fichier créé depuis U:**

    ![Fichier créé depuis U:](captures/img040.png){ loading=lazy }

    **Pilote HP**

    ![Pilote HP](captures/img041.png){ loading=lazy }

    **Choix du pilote**

    ![Choix du pilote](captures/img042.png){ loading=lazy }

    **Paramètres manuels**

    ![Paramètres manuels](captures/img043.png){ loading=lazy }

    **HP installée**

    ![HP installée](captures/img044.png){ loading=lazy }

    **Port TCP/IP HP**

    ![Port TCP/IP HP](captures/img045.png){ loading=lazy }

    **Connexion chez le binôme**

    ![Connexion chez le binôme](captures/img047.png){ loading=lazy }

    **HP par défaut chez le binôme**

    ![HP par défaut chez le binôme](captures/img048.png){ loading=lazy }

    **Ajout Xerox**

    ![Ajout Xerox](captures/img049.png){ loading=lazy }

    **Nouveau port TCP/IP**

    ![Nouveau port TCP/IP](captures/img050.png){ loading=lazy }

    **IP Xerox**

    ![IP Xerox](captures/img051.png){ loading=lazy }

    **Type de périphérique**

    ![Type de périphérique](captures/img052.png){ loading=lazy }

    **Pool d'imprimantes**

    ![Pool d'imprimantes](captures/img053.png){ loading=lazy }

    **Pilote Xerox**

    ![Pilote Xerox](captures/img054.png){ loading=lazy }

    **Get-Printer**

    ![Get-Printer](captures/img055.png){ loading=lazy }

    **Horaires 19h-3h**

    ![Horaires 19h-3h](captures/img056.png){ loading=lazy }

    **2e file en PowerShell**

    ![2e file en PowerShell](captures/img057.png){ loading=lazy }

    **Xerox Direction**

    ![Xerox Direction](captures/img058.png){ loading=lazy }

    **Ports de la 2e file**

    ![Ports de la 2e file](captures/img059.png){ loading=lazy }

    **Priorité 99**

    ![Priorité 99](captures/img060.png){ loading=lazy }

    **Dossier du spouleur**

    ![Dossier du spouleur](captures/img061.png){ loading=lazy }

    **/home sur PROFILS**

    ![/home sur PROFILS](captures/img034.png){ loading=lazy }

    **Droits NTFS commerciaux**

    ![Droits NTFS commerciaux](captures/img037.png){ loading=lazy }

    **Sécurité de l'imprimante HP**

    ![Sécurité de l'imprimante HP](captures/img046.png){ loading=lazy }

## Exercices

**Exercice 1** : avec DISKPART, sur le disque 1, passe en MBR, crée une partition principale de 15 Go, lettre E:, formatée en NTFS nommée DATA.

??? success "Correction"
    ```
    diskpart
    list disk
    select disk 1
    convert mbr
    create partition primary size=15360
    assign letter=E
    format fs=ntfs label="DATA" quick
    exit
    ```

**Exercice 2** : sous Debian, crée 3 partitions sur `sdb` (15 Go ext4, 15 Go ext4, le reste en xfs) et nomme-les PROFILS, DATA et LOGS.

??? success "Correction"
    ```bash
    fdisk /dev/sdb        # n p 1 +15G / n p 2 +15G / n p 3 (Entrée) / w
    mkfs.ext4 /dev/sdb1 && mkfs.ext4 /dev/sdb2
    apt install xfsprogs && mkfs.xfs /dev/sdb3
    e2label /dev/sdb1 PROFILS
    e2label /dev/sdb2 DATA
    xfs_admin -L LOGS /dev/sdb3
    lsblk -f
    ```

**Exercice 3** : remplace `/home` par la partition PROFILS sans perdre les données des utilisateurs, de façon permanente.

??? success "Correction"
    ```bash
    mount /dev/sdb1 /mnt
    cp -a /home/. /mnt/
    umount /mnt
    vim /etc/fstab        # LABEL=PROFILS  /home  ext4  defaults  0  2
    systemctl daemon-reload
    mount -a
    df -h /home
    ```

**Exercice 4** : monte DATA sur `/services` au démarrage, crée les 5 dossiers de service, chaque dossier accessible seulement à son groupe, et fais en sorte que les nouveaux fichiers de `/services` appartiennent à `grp_documentation`.

??? success "Correction"
    ```bash
    mkdir /services
    vim /etc/fstab        # LABEL=DATA  /services  ext4  defaults  0  2
    mount /services
    groupadd grp_documentation
    chgrp grp_documentation /services
    chmod 2775 /services
    cd /services && mkdir commercial comptabilite direction informatique logistique
    chgrp grp_commercial commercial      # idem pour chaque dossier
    chmod 2770 commercial comptabilite direction informatique logistique
    ls -ld /services /services/*
    ```

**Exercice 5** : partage `E:\Support_Info` en caché (contrôle total aux Administrateurs) en PowerShell, puis liste les partages en cmd.

??? success "Correction"
    ```powershell
    New-SmbShare -Name "support_info$" -Path "E:\Support_Info" -FullAccess "Administrateurs"
    ```
    ```bat
    net share
    ```

**Exercice 6** : depuis le poste du binôme, connecte le lecteur U: vers ce partage, reconnecté à chaque ouverture de session (2 méthodes).

??? success "Correction"
    1. Explorateur → *Connecter un lecteur réseau* → U: → `\\WIN11-XX\support_info$` → *Se reconnecter lors de la connexion*.
    2. `net use U: \\WIN11-XX\support_info$ /persistent:yes`

**Exercice 7** : calcule l'IP de l'imprimante si le Windows est en 10.107.200.89 et que le 3e octet vaut `10101000`.

??? success "Correction"
    `10101000` = 128 + 32 + 8 = 168 → **10.107.168.89**.

**Exercice 8** : installe une imprimante réseau en TCP/IP, partage-la et donne : impression à tous, gestion des documents à la compta, contrôle total aux informaticiens.

??? success "Correction"
    *Ajouter une imprimante* → paramètres manuels → nouveau port **Standard TCP/IP** → IP → pilote (*Disque fourni*).
    Propriétés → **Partage** → partager · **Sécurité** : Tout le monde = Imprimer, grp_comptabilite = Gestion des documents, grp_informatique = Gérer cette imprimante.

**Exercice 9** : mets en place un pool de 2 imprimantes utilisable seulement de 19h à 3h, avec une 2e file prioritaire pour la direction.

??? success "Correction"
    - Propriétés → **Ports** : cocher les 2 ports + *Activer le pool d'imprimante*.
    - **Avancé** : *Disponible de* 19:00 à 03:00.
    - 2e file : `Add-Printer -Name "Xerox Direction" -DriverName "Color C60 V4 PCL6" -PortName "10.107.168.90"`, cocher les 2 ports + pool, **Priorité 99**, sécurité réservée à grp_direction.

**Exercice 10** : déplace le dossier du spouleur d'impression sur `E:\Imprimante`.

??? success "Correction"
    Imprimantes et scanners → *Propriétés du serveur d'impression* → **Avancé** → Dossier du spouleur = `E:\Imprimante`.
