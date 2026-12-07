---
tags:
  - "Mise en situation professionnelle : systèmes clients"
---

# Partie 7 – Pour aller plus loin

!!! abstract "En bref"
    - `/var/log` sur **LOGS** : arrêter rsyslog, `cp -a` vers la nouvelle partition, ligne **UUID** xfs dans fstab, `mount -a`, relancer rsyslog.
    - Partage Windows monté sous Debian en **CIFS** avec un fichier d'identifiants (`chmod 600`) et **`vers=3.0`**.
    - Fichier d'échange Windows déplacé sur le 2e disque, **taille gérée par le système** (`sysdm.cpl`).
    - **LVM** sur `/opt` : `pvcreate` → `vgcreate` → `lvcreate -L 32G` → `mkfs.ext4` → fstab.
    - Excel : `SOMME`, `MOYENNE`, `MAX`, `MIN`, `NB` et `SI` + `ET` pour l'appréciation.

## Ce qui était demandé

- **Debian** : monter **LOGS** de façon permanente sur **/var/log** sans perdre d'information, puis vérifier que les journaux s'écrivent bien.
- **Debian** : monter le partage **Support_Info** du Windows avec le bon compte (attention à la **version de SMB**).
- **Windows** : déplacer le **fichier d'échange** à la racine de D: (taille gérée par le système).
- **Debian** : `/opt` géré en **LVM** : 2 nouveaux disques SCSI de **20 Go**, un volume logique de **32 Go** en ext4, monté sur `/opt` de façon permanente.
- **Excel** : compléter le fichier *Résultats_séminaire.xlsx* avec des formules.

## Ma procédure – /var/log sur LOGS

```bash
mkdir /mnt/logs
mount UUID=5a66961c-... /mnt/logs
systemctl stop rsyslog         # plus personne n'écrit dans /var/log pendant la copie
cp -a /var/log/. /mnt/logs/    # copie en gardant droits, propriétaires et dates
umount /mnt/logs
vim /etc/fstab
```
```
UUID=5a66961c-...   /var/log   xfs   defaults   0   2
```
```bash
systemctl daemon-reload
mount -a
df -h /var/log                 # /dev/sdb3   10G   /var/log
systemctl start rsyslog
```

!!! tip "Vérifier l'écriture des journaux"
    L'énoncé demande de vérifier après coup : `logger -p user.info test` puis `tail /var/log/syslog` (ou `journalctl -f`).

## Ma procédure – partage Windows en CIFS

```bash
apt install cifs-utils
mkdir /mnt/support_info
vim /root/.smbcred
```
```
username=admin
password=MotDePasse
domain=win11-XX
```
```bash
chmod 600 /root/.smbcred       # seul root peut lire le mot de passe
mount -t cifs //10.107.200.89/support_info /mnt/support_info -o credentials=/root/.smbcred,vers=3.0
ls /mnt/support_info
```

Montage permanent dans `/etc/fstab` :

```
//10.107.200.89/support_info   /mnt/support_info   cifs   credentials=/root/.smbcred,vers=3.0,_netdev   0   0
```

| Option | Rôle |
|---|---|
| `credentials=` | fichier avec identifiant / mot de passe (pas en clair dans fstab) |
| `vers=3.0` | version du protocole SMB acceptée par Windows |
| `_netdev` | attendre le réseau avant de monter |

```bash
umount /mnt/support_info && mount -a && df -h /mnt/support_info
touch /mnt/support_info/test_debian.txt && ls /mnt/support_info
```

## Ma procédure – fichier d'échange Windows

++win+r++ → `sysdm.cpl` → **Paramètres système avancés** → *Performances* → **Paramètres** → **Avancé** → *Mémoire virtuelle* → **Modifier** :

1. Décocher *Gestion automatique du fichier d'échange*.
2. **C:** → *Aucun fichier d'échange* → **Définir**.
3. **E: [DATA]** → *Taille gérée par le système* → **Définir** → OK → redémarrer.

```powershell
Get-CimInstance Win32_PageFileUsage | Select Name     # E:\pagefile.sys
```

## Ma procédure – LVM sur /opt

Ajouter 2 disques SCSI de 20 Go à la VM, puis vérifier qu'ils sont vus :

```bash
lsblk          # sdc et sdd : 20G, disk
```

```bash
pvcreate /dev/sdc /dev/sdd
vgcreate vg_opt /dev/sdc /dev/sdd
lvcreate -L 32G -n lv_opt vg_opt
pvs ; vgs ; lvs
mkfs.ext4 /dev/vg_opt/lv_opt

mount /dev/vg_opt/lv_opt /mnt && cp -a /opt/. /mnt/ && umount /mnt
vim /etc/fstab
```
```
/dev/vg_opt/lv_opt   /opt   ext4   defaults   0   2
```
```bash
systemctl daemon-reload
mount -a
df -h /opt      # /dev/mapper/vg_opt-lv_opt   32G   /opt
```

Le VG fait 40 Go (2 × 20 Go) : il reste **8 Go libres** pour agrandir le LV plus tard.

## Ma procédure – Excel (séminaire)

Colonnes : A = nom, B à E = notes des 4 matières, F = total, G = moyenne, H = assiduité, I = appréciation (ligne 4 = 1er élève, élèves de la ligne 4 à 11).

| Case | Formule |
|---|---|
| Total par élève | `=SOMME(B4:E4)` |
| Moyenne par élève | `=MOYENNE(B4:E4)` |
| Total par matière | `=SOMME(B4:B11)` |
| Moyenne par matière | `=MOYENNE(B4:B11)` |
| Note maximum | `=MAX(B4:B11)` |
| Note minimum | `=MIN(B4:B11)` |
| Nombre d'élèves | `=NB(B4:B11)` |

Appréciation :

```
=SI(ET(G4>10;H4>10);"Bien";SI(ET(G4<=10;H4>=10);"En Progrès";SI(ET(G4>=10;H4<10);"Trop d'absences";"En danger !")))
```

| Moyenne | Assiduité | Appréciation |
|---|---|---|
| > 10 | > 10 | Bien |
| ≤ 10 | ≥ 10 | En Progrès |
| ≥ 10 | < 10 | Trop d'absences |
| < 10 | < 10 | En danger ! |

!!! note "Les formules"
    Mon dossier montre le tableau rempli, pas les formules : celles-ci donnent les mêmes résultats (adapte les lettres de colonnes à ton fichier).

## Captures de mon dossier

??? example "Voir les captures (21)"

    **Copie de /var/log**

    ![Copie de /var/log](captures/img094.png){ loading=lazy }

    **fstab /var/log**

    ![fstab /var/log](captures/img093.png){ loading=lazy }

    **/var/log monté**

    ![/var/log monté](captures/img092.png){ loading=lazy }

    **Dossier et identifiants CIFS**

    ![Dossier et identifiants CIFS](captures/img095.png){ loading=lazy }

    **Montage CIFS**

    ![Montage CIFS](captures/img099.png){ loading=lazy }

    **fstab CIFS**

    ![fstab CIFS](captures/img098.png){ loading=lazy }

    **Test d'écriture**

    ![Test d'écriture](captures/img097.png){ loading=lazy }

    **sysdm.cpl**

    ![sysdm.cpl](captures/img100.png){ loading=lazy }

    **Propriétés système**

    ![Propriétés système](captures/img101.png){ loading=lazy }

    **Options de performances**

    ![Options de performances](captures/img102.png){ loading=lazy }

    **C: sans fichier d'échange**

    ![C: sans fichier d'échange](captures/img103.png){ loading=lazy }

    **E: géré par le système**

    ![E: géré par le système](captures/img104.png){ loading=lazy }

    **pagefile sur E:**

    ![pagefile sur E:](captures/img105.png){ loading=lazy }

    **Nouveaux disques**

    ![Nouveaux disques](captures/img106.png){ loading=lazy }

    **Création LVM**

    ![Création LVM](captures/img107.png){ loading=lazy }

    **Copie de /opt**

    ![Copie de /opt](captures/img108.png){ loading=lazy }

    **fstab /opt**

    ![fstab /opt](captures/img109.png){ loading=lazy }

    **/opt monté**

    ![/opt monté](captures/img110.png){ loading=lazy }

    **Tableau Excel rempli**

    ![Tableau Excel rempli](captures/img112.png){ loading=lazy }

    **Fichier .smbcred**

    ![Fichier .smbcred](captures/img096.png){ loading=lazy }

    **Vérification après redémarrage**

    ![Vérification après redémarrage](captures/img111.png){ loading=lazy }

## Exercices

**Exercice 1** : déplace `/var/log` sur une nouvelle partition xfs sans perdre de journaux, de façon permanente, puis vérifie que les journaux s'écrivent.

??? success "Correction"
    ```bash
    mkdir /mnt/logs && mount /dev/sdb3 /mnt/logs
    systemctl stop rsyslog
    cp -a /var/log/. /mnt/logs/
    umount /mnt/logs
    vim /etc/fstab        # UUID=...  /var/log  xfs  defaults  0  2
    systemctl daemon-reload && mount -a
    systemctl start rsyslog
    logger test && tail /var/log/syslog
    ```

**Exercice 2** : monte le partage `support_info` du Windows dans `/mnt/support_info` en SMB 3.0, sans écrire le mot de passe dans `/etc/fstab`, et rends le montage permanent.

??? success "Correction"
    ```bash
    apt install cifs-utils
    mkdir /mnt/support_info
    vim /root/.smbcred        # username= / password= / domain=
    chmod 600 /root/.smbcred
    vim /etc/fstab
    ```
    ```
    //10.107.200.89/support_info  /mnt/support_info  cifs  credentials=/root/.smbcred,vers=3.0,_netdev  0  0
    ```
    ```bash
    mount -a && df -h /mnt/support_info
    ```

**Exercice 3** : déplace le fichier d'échange de C: vers le 2e disque, taille gérée par le système, et vérifie.

??? success "Correction"
    `sysdm.cpl` → Avancé → Performances → Paramètres → Avancé → Mémoire virtuelle → Modifier → décocher la gestion auto → C: *Aucun fichier d'échange* → E: *Taille gérée par le système* → redémarrer.
    ```powershell
    Get-CimInstance Win32_PageFileUsage | Select Name
    ```

**Exercice 4** : avec 2 disques de 20 Go, crée un LV de 32 Go en ext4 monté sur `/opt` de façon permanente.

??? success "Correction"
    ```bash
    pvcreate /dev/sdc /dev/sdd
    vgcreate vg_opt /dev/sdc /dev/sdd
    lvcreate -L 32G -n lv_opt vg_opt
    mkfs.ext4 /dev/vg_opt/lv_opt
    vim /etc/fstab        # /dev/vg_opt/lv_opt  /opt  ext4  defaults  0  2
    mount -a && df -h /opt
    ```

**Exercice 5** : combien de place reste-t-il dans le VG ? Avec quelle commande le vois-tu ?

??? success "Correction"
    40 Go − 32 Go = **8 Go** libres (un peu moins en pratique) · `vgs` (colonne `VFree`).

**Exercice 6** : écris la formule de l'appréciation (moyenne en G4, assiduité en H4).

??? success "Correction"
    ```
    =SI(ET(G4>10;H4>10);"Bien";SI(ET(G4<=10;H4>=10);"En Progrès";SI(ET(G4>=10;H4<10);"Trop d'absences";"En danger !")))
    ```
