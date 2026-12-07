---
tags:
  - Systèmes clients Microsoft
---

# TP révision – Windows en ligne de commande

!!! abstract "Le principe"
    Tout se fait **en ligne de commande** (cmd ou PowerShell, c'est indiqué à chaque mission), sur ta VM **Win10**.
    L'énoncé donne seulement l'objectif : à toi de retrouver la commande (fiche, `help`, `Get-Command`, `Get-Help`).
    Le corrigé est replié sous chaque partie : ne l'ouvre qu'après avoir essayé.
    Durée : 1 h 30 à 2 h.

## Préparation

- [ ] VM Win10 éteinte : prends un **snapshot** nommé `avant-TP-revision`
- [ ] Ajoute à la VM un **disque virtuel de 5 Go** (vide), puis démarre-la
- [ ] Ouvre une session avec un compte **administrateur**
- [ ] Ouvre **un cmd et un PowerShell, tous les deux en administrateur**
- [ ] Crée le dossier `C:\TP` (il recevra tes fichiers de résultat)

??? success "Corrigé – Préparation"
    - Snapshot : VMware > VM > Snapshot > *Take Snapshot*
    - Disque : VM > Settings > *Add…* > Hard Disk > 5 GB
    - Admin : clic droit sur cmd / PowerShell > *Exécuter en tant qu'administrateur*
    - `mkdir C:\TP` (cmd) ou `New-Item -Path C:\TP -ItemType Directory` (PS)

---

## Mission 1 – Se débrouiller avec l'aide (PowerShell)

1. Affiche la version de PowerShell installée.
2. Trouve toutes les cmdlets qui **créent** quelque chose en rapport avec un **groupe local**.
3. Trouve tous les alias de la cmdlet qui liste le contenu d'un dossier.
4. Affiche **seulement les exemples** de l'aide de la cmdlet qui crée un partage SMB.
5. En cmd, enregistre l'aide de la commande d'arrêt dans `C:\TP\aide.txt`.

**Résultat attendu** : `aide.txt` contient l'aide complète de la commande.

??? success "Corrigé – Mission 1"
    ```powershell
    $PSVersionTable
    Get-Command new-*localgroup*                 # → New-LocalGroup
    Get-Alias -Definition Get-ChildItem          # → dir, gci, ls
    Get-Help -Examples New-SmbShare              # (si l'aide est vide : Update-Help)
    ```
    ```
    help shutdown > C:\TP\aide.txt
    ```

---

## Mission 2 – Diagnostic réseau (cmd)

1. Relève l'**adresse MAC**, l'**IP**, la **passerelle** et le **serveur DNS** de ta carte.
2. Affiche le cache DNS, puis vide-le.
3. Teste ta passerelle avec **exactement 4** requêtes.
4. Affiche la route jusqu'à `8.8.8.8` **sans résolution de noms** et avec **10 sauts maximum**.
5. Trouve l'adresse IP de `www.eni.fr` et le serveur DNS qui t'a répondu.
6. Affiche toutes les connexions et les ports en écoute, **en format numérique**.
7. Libère ton adresse DHCP puis redemande-en une. (Si ta carte est en IP fixe, passe cette étape.)

**Résultat attendu** : tu sais répondre à « ma VM a-t-elle accès à Internet, et sinon où ça coince ? ».

??? success "Corrigé – Mission 2"
    ```
    ipconfig /all
    ipconfig /displaydns
    ipconfig /flushdns
    ping -n 4 <IP_passerelle>
    tracert /d /h 10 8.8.8.8
    nslookup www.eni.fr
    netstat -an
    ipconfig /release
    ipconfig /renew
    ```
    Rappel : une IP en **169.254.x.x** = APIPA, aucun DHCP joignable.

---

## Mission 3 – Diagnostic réseau (PowerShell)

1. Liste tes cartes réseau avec **seulement** leur nom, leur état et leur vitesse.
2. Même chose, mais **uniquement** les cartes actives.
3. Liste les règles de pare-feu **activées** avec leur nom affiché, leur profil, leur sens et leur action. Enregistre le résultat dans `C:\TP\parefeu.txt`.

??? success "Corrigé – Mission 3"
    ```powershell
    Get-NetAdapter | Select Name,Status,LinkSpeed
    Get-NetAdapter | Select Name,Status,LinkSpeed | Where Status -like Up
    Get-NetFirewallRule | Where Enabled -like 'True' |
      Select DisplayName,Profile,Direction,Action > C:\TP\parefeu.txt
    ```

---

## Mission 4 – Utilisateurs et groupes

1. **En cmd** : crée l'utilisateur `rev.alice` **sans que le mot de passe s'affiche** à l'écran.
2. **En PowerShell** : crée le groupe local `L_Revision`.
3. **En cmd** : ajoute `rev.alice` à `L_Revision`.
4. **En PowerShell** : crée `rev.bob` (sans mot de passe), ajoute-le à `L_Revision`, puis **désactive** son compte.
5. Affiche nom, SID et description de tous les utilisateurs locaux.
6. Affiche nom et SID des membres de `L_Revision`.
7. Affiche **ton propre** SID, puis la liste de tes groupes.

**Résultat attendu** : `L_Revision` contient 2 membres, `rev.bob` apparaît désactivé (`Enabled = False`).

??? success "Corrigé – Mission 4"
    ```
    net user rev.alice * /add
    net localgroup L_Revision rev.alice /add
    ```
    ```powershell
    New-LocalGroup -Name L_Revision
    New-LocalUser -Name rev.bob -NoPassword
    Add-LocalGroupMember -Group L_Revision -Member rev.bob
    Disable-LocalUser -Name rev.bob
    Get-LocalUser | Select Name,SID,Description,Enabled
    Get-LocalGroupMember -Name L_Revision | Select Name,SID
    ```
    ```
    whoami /user
    whoami /groups
    ```
    Pas de dossier `C:\Users\rev.alice` ? Normal : le profil n'est créé qu'à la **1re ouverture de session**.

---

## Mission 5 – Stockage (PowerShell)

Sur le **disque de 5 Go** ajouté (vérifie bien son numéro, ne touche pas au disque système !) :

1. Affiche numéro, taille et type de table de partitions de tous les disques.
2. Initialise le nouveau disque en **GPT**.
3. Crée une partition qui prend **tout l'espace**, avec une lettre attribuée automatiquement.
4. Change sa lettre en `R`.
5. Formate-la en **NTFS** avec le nom de volume `REVISION`.
6. Vérifie avec la liste des volumes.

**Bonus diskpart (cmd)** : retrouve le volume `REVISION` dans diskpart et donne-lui temporairement la lettre `K`, puis remets `R`.

??? success "Corrigé – Mission 5"
    ```powershell
    Get-Disk | Select Number,Size,PartitionStyle     # le disque de 5 Go, ex. n° 1
    Initialize-Disk -Number 1                          # GPT par défaut
    New-Partition -DiskNumber 1 -UseMaximumSize -AssignDriveLetter
    Set-Partition -DiskNumber 1 -PartitionNumber 2 -NewDriveLetter R
    Format-Volume -DriveLetter R -FileSystem NTFS -NewFileSystemLabel REVISION
    Get-Volume
    ```
    Sur un disque GPT, la partition 1 est la partition réservée (MSR) : la tienne est en général la **n° 2** (vérifie avec `Get-Partition -DiskNumber 1`).
    ```
    diskpart
    list volume
    select volume <n° de REVISION>
    assign letter=K
    assign letter=R          (une nouvelle lettre remplace l'ancienne)
    exit
    ```

---

## Mission 6 – NTFS et partage

1. Crée le dossier `R:\Echange`.
2. Droits **NTFS** : `L_Revision` doit pouvoir **modifier** dans `R:\Echange` (graphique autorisé pour cette étape).
3. **En PowerShell** : affiche le détail des droits NTFS de `R:\Echange` et vérifie que `L_Revision` y est.
4. **En cmd** : partage `R:\Echange` sous le nom `Echange` en respectant la **bonne pratique du cours** sur les droits de partage.
5. **En PowerShell** : partage aussi `R:\Echange` sous le nom `Echange2`, même bonne pratique.
6. Liste les partages de la machine, puis affiche **qui accède** à `Echange`.
7. Affiche le nom et le chemin des **partages administratifs** uniquement. Quel dossier se cache derrière `ADMIN$` ?
8. Connecte `\\localhost\Echange` sur le lecteur `Z:` en cmd, et `\\localhost\Echange2` sur `S:` en PowerShell. Crée un fichier dans `Z:` et vérifie qu'il apparaît dans `R:\Echange`.

**Résultat attendu** : un fichier créé via `Z:` est visible dans `R:\Echange` et dans `S:`.

??? success "Corrigé – Mission 6"
    ```powershell
    New-Item -Path R:\Echange -ItemType Directory
    ```
    NTFS : Propriétés de `R:\Echange` > **Sécurité** > Modifier > Ajouter `L_Revision` > cocher **Modification**.
    ```powershell
    (Get-Acl R:\Echange).Access
    ```
    ```
    net share Echange=R:\Echange /grant:"utilisateurs authentifiés",FULL
    ```
    ```powershell
    New-SmbShare -Name Echange2 -Path R:\Echange -FullAccess "Utilisateurs authentifiés"
    Get-SmbShare
    Get-SmbShareAccess Echange
    Get-SmbShare | Select Name,Path | Where Name -like *$     # ADMIN$ → C:\Windows
    ```
    ```
    net use z: \\localhost\Echange
    ```
    ```powershell
    New-SmbMapping -LocalPath 'S:' -RemotePath '\\localhost\Echange2'
    ```
    Bonne pratique : partage en **Utilisateurs authentifiés / Contrôle total**, les droits fins se font en **NTFS** sur un **groupe** (le plus restrictif des deux l'emporte).
    Sur un Windows en anglais : `"Authenticated Users"`.

---

## Mission 7 – Redirections, filtres et formatage (PowerShell)

1. Enregistre la liste des utilisateurs locaux dans `C:\TP\users.txt`, puis **ajoute** la date du jour **à la fin** du même fichier. Affiche le fichier.
2. Affiche un fichier qui n'existe pas en envoyant l'erreur **dans le vide**.
3. Recommence en envoyant la sortie **et** l'erreur dans `C:\TP\log.txt`.
4. Affiche le **numéro du jour de l'année**.
5. Liste les services **en cours d'exécution ET en démarrage automatique** (nom et état).
6. Affiche les volumes qui ont **plus de 1 Go libre**, en **liste**, avec leur nom, leur lettre et leur système de fichiers.
7. Affiche les ID des processus sur **5 colonnes**.
8. Affiche les ouvertures de session réussies (ID 4624) avec leur heure et leur message.

??? success "Corrigé – Mission 7"
    ```powershell
    Get-LocalUser > C:\TP\users.txt
    Get-Date >> C:\TP\users.txt
    Get-Content C:\TP\users.txt
    Get-Content C:\TP\absent.txt 2>$null
    Get-Content C:\TP\absent.txt > C:\TP\log.txt 2>&1
    Get-Date | Select DayOfYear
    Get-Service | Where -FilterScript { $_.Status -like "Running" -and $_.StartType -like "Automatic" } | Select Name,Status
    Get-Volume | Where SizeRemaining -gt 1GB | FL FileSystemLabel,DriveLetter,FileSystemType
    Get-Process | FW -Property ID -Column 5
    Get-EventLog -LogName Security | Where EventID -eq 4624 | Select EventID,TimeWritten,Message
    ```
    Pièges : l'espace libre c'est **`SizeRemaining`** (pas `Size`) ; le `Format-*` se met **toujours en dernier**.

---

## Mission 8 – Pilotes et matériel (cmd)

1. Exporte la liste **détaillée** des pilotes installés dans `C:\TP\pilotes.csv` (format CSV).
2. Exporte l'état de **signature** des pilotes dans `C:\TP\signatures.csv`.
3. Liste les pilotes **tiers** (oemXX.inf) présents dans le magasin.
4. Ouvre l'outil qui donne le détail du matériel.

??? success "Corrigé – Mission 8"
    ```
    driverquery /v /fo CSV > C:\TP\pilotes.csv
    driverquery /si /fo CSV > C:\TP\signatures.csv
    pnputil /enum-drivers
    msinfo32
    ```

---

## Mission 9 – Ouvrir les consoles au clavier

Sans passer par les menus (++win+r++ ou cmd), ouvre l'outil qui sert à :

1. gérer les disques · 2. gérer les utilisateurs et groupes locaux · 3. voir les cartes réseau · 4. voir les dossiers partagés et les sessions ouvertes · 5. gérer les pilotes · 6. créer un point de restauration / autoriser le Bureau à distance · 7. activer ou désactiver le pare-feu · 8. modifier la stratégie de mot de passe locale · 9. éditer le registre.

??? success "Corrigé – Mission 9"
    1 `diskmgmt.msc` · 2 `lusrmgr.msc` · 3 `ncpa.cpl` · 4 `fsmgmt.msc` · 5 `devmgmt.msc` · 6 `sysdm.cpl` · 7 `firewall.cpl` · 8 `secpol.msc` · 9 `regedit`

---

## Remise en état

Remets la VM comme avant le TP. **Méthode recommandée** : éteins la VM et **restaure le snapshot** `avant-TP-revision`, puis retire le disque de 5 Go des paramètres de la VM.

??? success "Corrigé – Nettoyage à la main (si tu ne restaures pas le snapshot)"
    Les commandes marquées ★ n'ont pas été vues en cours, elles servent juste à nettoyer.
    ```
    net use z: /delete                         ★
    net share Echange /delete                  ★
    ```
    ```powershell
    Remove-SmbMapping -LocalPath 'S:' -Force         # ★
    Remove-SmbShare -Name Echange2 -Force            # ★
    Remove-LocalUser -Name rev.alice, rev.bob
    Remove-LocalGroup -Name L_Revision
    Remove-Item -Path C:\TP -Recurse                 # ★
    ```
    Puis éteins la VM, VM > Settings, et retire le disque de 5 Go (*Remove*).
    Vérifie : `Get-LocalUser`, `Get-SmbShare`, `net use` ne montrent plus rien du TP.
