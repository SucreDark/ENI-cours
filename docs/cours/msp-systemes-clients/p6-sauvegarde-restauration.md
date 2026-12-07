---
tags:
  - "Mise en situation professionnelle : systèmes clients"
---

# Partie 6 – Sauvegarde et restauration

!!! abstract "En bref"
    - Debian : script **tar** (`/home` + `/services`) planifié par **cron** à **12h30** (`30 12 * * *`), copie vers le Debian du binôme avec **scp**.
    - Windows : nouveau disque de **60 Go** (`Initialize-Disk`, `New-Partition`, `Format-Volume`).
    - **Image système** : `wbadmin start backup -backupTarget:G: -include:C: -allCritical -quiet`.
    - Sauvegarde planifiée du dossier Support_Info vers le partage du binôme à **12h45**.
    - Points de restauration sur C: limités à **8 %** : `vssadmin resize shadowstorage /for=C: /on=C: /maxsize=8%`.

## Ce qui était demandé

- **Debian** :
    - sauvegarde **quotidienne à 12h30** en fichiers **tar** des données personnelles et des dossiers de service ;
    - copie des fichiers avec **scp** vers un dossier du Debian du binôme (installer `scp` si besoin).
- **Windows** :
    - ajouter un disque de **60 Go** ;
    - faire une **image système** pour restaurer tout le système en cas de panne ;
    - sauvegarde **journalière à 12h45** du dossier Support_Info, vers le partage Support_Info du binôme (dans un dossier créé pour ça) ;
    - points de restauration sur **C:** avec **8 %** du disque.

## Ma procédure – Debian

### Le script `/usr/local/bin/sauvegarde.sh`

!!! note "Script"
    Mon dossier montre la crontab et le résultat du script, pas son contenu : voici une version qui donne le même résultat (`home-AAAA-MM-JJ.tar.gz` et `services-AAAA-MM-JJ.tar.gz` copiés chez le binôme).

```bash
#!/bin/bash
# Sauvegarde quotidienne de /home et /services, copiée chez le binôme
DATE=$(date +%F)
DEST=/root/sauvegardes
mkdir -p $DEST

tar -czf $DEST/home-$DATE.tar.gz /home
tar -czf $DEST/services-$DATE.tar.gz /services

scp $DEST/home-$DATE.tar.gz $DEST/services-$DATE.tar.gz binome@IP_DEBIAN_BINOME:/sauvegardes_distantes/
```

```bash
chmod +x /usr/local/bin/sauvegarde.sh
/usr/local/bin/sauvegarde.sh          # test à la main
```

`tar: Suppression de « / » au début des noms des membres` est normal : tar enregistre des chemins relatifs.

### Planification

```bash
crontab -e
```
```
30 12 * * * /usr/local/bin/sauvegarde.sh
```

### Côté binôme : dossier de réception

```bash
mkdir /sauvegardes_distantes
chown binome:binome /sauvegardes_distantes
ls -lh /sauvegardes_distantes
```

!!! warning "scp sans mot de passe"
    Lancé par cron, `scp` ne peut pas taper de mot de passe : il faut une **clé SSH** (`ssh-keygen` puis `ssh-copy-id binome@IP_DEBIAN_BINOME`), sinon la copie automatique échoue.

## Ma procédure – Windows

### Disque de 60 Go

```powershell
Get-Disk
Initialize-Disk -Number 2 -PartitionStyle GPT
New-Partition -DiskNumber 2 -UseMaximumSize -DriveLetter G | Format-Volume -FileSystem NTFS -NewFileSystemLabel "SAUVEGARDE"
```

### Image système

```powershell
wbadmin start backup -backupTarget:G: -include:C: -allCritical -quiet
```

| Option | Rôle |
|---|---|
| `-backupTarget:G:` | destination |
| `-include:C:` | volume à sauvegarder |
| `-allCritical` | tous les volumes nécessaires au démarrage (image système complète) |
| `-quiet` | sans confirmation |

### Sauvegarde planifiée de Support_Info

Panneau de configuration → *Système et sécurité* → **Sauvegarder et restaurer (Windows 7)** → *Configurer la sauvegarde* :

1. Destination : *Enregistrer sur un réseau* → `\\WIN11-BINOME\support_info\support informatique\`.
2. *Me laisser choisir* → cocher le dossier **Support_Info**.
3. Fréquence : **Tous les jours** (l'assistant ne propose que des heures pleines, donc 12:00).

Passer à **12h45** en PowerShell, en modifiant la tâche planifiée créée par l'assistant :

```powershell
Get-ScheduledTask | Where-Object { $_.TaskPath -like "*Backup*" } | Select TaskPath, TaskName
$t = New-ScheduledTaskTrigger -Daily -At 12:45
Set-ScheduledTask -TaskPath "\Microsoft\Windows\WindowsBackup\" -TaskName "AutomaticBackup" -Trigger $t
Get-ScheduledTaskInfo -TaskPath "\Microsoft\Windows\WindowsBackup\" -TaskName "AutomaticBackup" | Select NextRunTime
```

### Points de restauration à 8 %

```powershell
Enable-ComputerRestore -Drive "C:\"
vssadmin resize shadowstorage /for=C: /on=C: /maxsize=8%
vssadmin list shadowstorage
```

Résultat : *Espace maximal du volume de cliché instantané : 5,03 Go (8 %)*.

## Captures de mon dossier

??? example "Voir les captures (12)"

    **crontab**

    ![crontab](captures/img080.png){ loading=lazy }

    **Exécution du script**

    ![Exécution du script](captures/img081.png){ loading=lazy }

    **Disque de 60 Go**

    ![Disque de 60 Go](captures/img083.png){ loading=lazy }

    **wbadmin**

    ![wbadmin](captures/img084.png){ loading=lazy }

    **Disque SAUVEGARDE**

    ![Disque SAUVEGARDE](captures/img085.png){ loading=lazy }

    **Sauvegarder et restaurer**

    ![Sauvegarder et restaurer](captures/img086.png){ loading=lazy }

    **Destination réseau**

    ![Destination réseau](captures/img087.png){ loading=lazy }

    **Fréquence**

    ![Fréquence](captures/img089.png){ loading=lazy }

    **Passage à 12h45**

    ![Passage à 12h45](captures/img090.png){ loading=lazy }

    **Points de restauration 8 %**

    ![Points de restauration 8 %](captures/img091.png){ loading=lazy }

    **Réception chez le binôme**

    ![Réception chez le binôme](captures/img082.png){ loading=lazy }

    **Éléments sauvegardés**

    ![Éléments sauvegardés](captures/img088.png){ loading=lazy }

## Exercices

**Exercice 1** : écris un script qui archive `/home` et `/services` en `.tar.gz` avec la date dans le nom.

??? success "Correction"
    ```bash
    #!/bin/bash
    DATE=$(date +%F)
    tar -czf /root/sauvegardes/home-$DATE.tar.gz /home
    tar -czf /root/sauvegardes/services-$DATE.tar.gz /services
    ```

**Exercice 2** : planifie ce script tous les jours à 12h30.

??? success "Correction"
    ```bash
    crontab -e
    ```
    ```
    30 12 * * * /usr/local/bin/sauvegarde.sh
    ```

**Exercice 3** : copie les archives vers `/sauvegardes_distantes` sur le Debian du binôme, sans qu'un mot de passe soit demandé.

??? success "Correction"
    ```bash
    ssh-keygen
    ssh-copy-id binome@IP_DEBIAN_BINOME
    scp /root/sauvegardes/*.tar.gz binome@IP_DEBIAN_BINOME:/sauvegardes_distantes/
    ```

**Exercice 4** : sous Windows, initialise le nouveau disque 2 en GPT, crée une partition sur tout le disque en G: et formate-la en NTFS « SAUVEGARDE ».

??? success "Correction"
    ```powershell
    Initialize-Disk -Number 2 -PartitionStyle GPT
    New-Partition -DiskNumber 2 -UseMaximumSize -DriveLetter G | Format-Volume -FileSystem NTFS -NewFileSystemLabel "SAUVEGARDE"
    ```

**Exercice 5** : fais une image système de C: sur G: en ligne de commande.

??? success "Correction"
    ```powershell
    wbadmin start backup -backupTarget:G: -include:C: -allCritical -quiet
    ```

**Exercice 6** : la sauvegarde Windows est planifiée à 12:00, passe-la à 12h45 en PowerShell.

??? success "Correction"
    ```powershell
    $t = New-ScheduledTaskTrigger -Daily -At 12:45
    Set-ScheduledTask -TaskPath "\Microsoft\Windows\WindowsBackup\" -TaskName "AutomaticBackup" -Trigger $t
    ```

**Exercice 7** : active les points de restauration sur C: et réserve-leur 8 % du disque.

??? success "Correction"
    ```powershell
    Enable-ComputerRestore -Drive "C:\"
    vssadmin resize shadowstorage /for=C: /on=C: /maxsize=8%
    vssadmin list shadowstorage
    ```
