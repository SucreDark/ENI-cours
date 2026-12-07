---
tags:
  - Fiche mémo
---

# Révision – Fiche commandes Windows

<div class="fiche-actions" markdown="0"><button class="exo-btn" onclick="window.print()">🖨 Imprimer / PDF</button></div>

!!! abstract "En bref"
    Toutes les commandes **cmd** et **PowerShell** vues en Base des réseaux (M5) et en Systèmes clients Microsoft (M3 à M13), rangées par thème. Rien de plus que le cours.

## 1. Les deux shells

| | cmd | PowerShell |
|---|---|---|
| Nature | Interpréteur WinNT (`cmd.exe`) | Shell **et** langage de script, **orienté objet** (.NET) |
| Syntaxe | `commande /option paramètre` | `Verbe-Nom -Paramètre argument` |
| Aide | `help copy`, `commande /?` | `Get-Help x`, `x -?`, `Get-Help -Examples x` |
| Casse | Insensible | Insensible |

- Syntaxe de l'aide : `[ ]` facultatif · `{ }` un choix parmi · `|` l'un OU l'autre · `…` répétable
- Quotes pour les espaces : `'Mes Documents'`
- Verbes courants : `Get` `Set` `New` `Remove` `Add` · `Get-Verb` liste les verbes reconnus

## 2. Aide et découverte (PowerShell)

| Commande | Rôle |
|---|---|
| `$PSVersionTable` | Version de PowerShell |
| `Get-Command new-*user*` | Trouver une commande (jokers `*`) |
| `Get-Help x` · `-Examples` · `-ShowWindow` · `-Online` | Aide, exemples, fenêtre, site MS |
| `Help about_*` | Liste des concepts |
| `Update-Help` (`-Force`) | Mettre l'aide à jour (admin) |
| `Get-Alias` | Alias (`dir`/`ls`/`gci` = `Get-ChildItem`) |
| `Get-ChildItem -Path C:\Users` | Lister un dossier |
| `Get-Content fichier` | Afficher un fichier (`gc`, `type`, `cat`) |
| `Set-Location C:\` | Changer de dossier (`cd`) |
| `x \| Select *` · `(x).Propriete` | Toutes les propriétés · une seule |

Touches : ++tab++ complétion · ++ctrl+space++ propositions · ++esc++ efface la ligne · ++arrow-up++ historique · ++ctrl+c++ stoppe · `cls` / `exit`.

## 3. Réseau

| cmd | Rôle |
|---|---|
| `ipconfig` / `ipconfig /all` | Config IP / détaillée (MAC, DHCP, DNS) |
| `ipconfig /release` · `/renew` | Libérer · redemander une IP DHCP |
| `ipconfig /flushdns` · `/displaydns` · `/registerdns` | Vider · afficher le cache DNS · réenregistrer |
| `ping -n 4 IP` · `ping -t IP` | 4 requêtes · en continu (++ctrl+c++) |
| `tracert /d /h 15 /w 1000 nom` | Route : sans noms, 15 sauts max, attente ms (`/4` `/6`) |
| `nslookup nom` | Résolution DNS |
| `netstat -an` · `-a` · `-n` · `-r` · `-e` | Connexions/ports · routage · stats |

PowerShell : `Get-NetAdapter | Select Name,Status,LinkSpeed` · `Get-NetFirewallRule`

Consoles : `ncpa.cpl` (cartes réseau) · `firewall.cpl` (pare-feu). Ping entrant **bloqué par défaut**. APIPA = 169.254.0.0/16.

## 4. Stockage

=== "diskpart (cmd)"

    ```
    diskpart
    list disk
    select disk 1
    list volume
    select volume 1
    format FS=NTFS LABEL=COMMUN QUICK
    assign letter=K
    ```

=== "PowerShell"

    ```powershell
    Get-Disk | Select Number,Size,PartitionStyle
    Initialize-Disk -Number 1                 # GPT par défaut (-PartitionStyle MBR)
    New-Partition -DiskNumber 1 -UseMaximumSize -AssignDriveLetter
    Set-Partition -DiskNumber 1 -PartitionNumber 2 -NewDriveLetter F
    Format-Volume -DriveLetter F              # NTFS par défaut
    Set-Volume -DriveLetter C -NewFileSystemLabel "System"
    Get-Volume
    ```

Console : `diskmgmt.msc`.

## 5. Utilisateurs et groupes

| cmd | Rôle |
|---|---|
| `net user Romain * /add` | Créer (mot de passe masqué) |
| `net localgroup L_Groupe Romain /add` | Ajouter à un groupe |
| `whoami` · `/user` · `/groups` | Jeton d'accès, SID, groupes |

```powershell
Get-LocalUser | Select Name,SID,Description
New-LocalUser / Set-LocalUser / Rename-LocalUser
Enable-LocalUser / Disable-LocalUser / Remove-LocalUser
{Get|Set|New|Remove}-LocalGroup
{Add|Get|Remove}-LocalGroupMember          # Get-LocalGroupMember -Name L_X | Select Name,SID
```

Consoles : `lusrmgr.msc` · `compmgmt.msc` · profils via `sysdm.cpl` · UAC via `secpol.msc`.

## 6. NTFS et partages

| Commande | Rôle |
|---|---|
| `Get-Acl M:\2022` · `(Get-Acl M:\2022).Access` | Droits NTFS · détail |
| `Set-Acl` | Modifier une ACL |
| `net share commun=d:\Dossier /grant:"utilisateurs authentifiés",FULL` | Partager (cmd) |
| `New-SmbShare -Name X -Path D:\X -FullAccess "Authenticated Users"` | Partager (PS) |
| `Get-SmbShare` · `Get-SmbShareAccess N$` | Lister · qui accède |
| `net view` | Lister les partages |
| `net use z: \\serveur\partage` | Lecteur réseau (cmd) |
| `New-SmbMapping -LocalPath 'R:' -RemotePath '\\SRV\Partage'` | Lecteur réseau (PS) |
| `mstsc /v:serveur` | Bureau à distance |

Accès effectif = droits **partage** puis **NTFS** (le plus restrictif). Bonne pratique : partage *Utilisateurs authentifiés* + droits fins en NTFS sur des **groupes**. Console : `fsmgmt.msc`.

## 7. Pilotes, imprimantes, maintenance, déploiement

| Commande | Rôle |
|---|---|
| `msinfo32` | Détail du matériel |
| `driverquery /v /fo CSV > pilotes.csv` · `/si` | Pilotes installés · signés |
| `pnputil /enum-drivers` · `/add-driver x.inf` | Pilotes tiers · ajout au magasin |
| `Get-Printer -Name "HP" \| Select Name,Shared,ShareName,PortName` | Imprimantes |
| `shutdown /r /t 0` · `shutdown /r /o` | Redémarrer · redémarrer dans **WinRE** |
| `sysprep.exe /oobe /generalize /shutdown` | Généraliser un master (`C:\Windows\System32\sysprep`) |
| `Get-WinEvent -LogName System -Oldest -MaxEvents 1` | Plus vieil événement |
| `Get-EventLog -LogName Security \| Where EventID -eq 4624` | Ouvertures de session |

Consoles : `devmgmt.msc` · `sysdm.cpl` (points de restauration, Bureau à distance) · `regedit` · `secpol.msc` · `mmc` (GPO locales).

## 8. PowerShell : redirections, pipeline, filtres

| Syntaxe | Rôle |
|---|---|
| `>` / `>>` | Sortie → fichier (écrase / ajoute) |
| `2>` / `2>>` | Erreurs → fichier |
| `> log.txt 2>&1` | Sortie **et** erreurs |
| `2>$null` | Erreurs dans le vide |
| `a \| b` | Sortie de `a` → entrée de `b` |

Opérateurs : `-eq` `-ne` `-gt` `-ge` `-lt` `-le` `-like` `-notlike` (préfixe `c` = sensible à la casse : `-ceq`).

```powershell
Get-NetAdapter | Select Name,Status,LinkSpeed | Where Status -like Up
Get-Service | Where -FilterScript { $_.Status -like "Running" -and $_.StartType -like "Automatic" }
Get-Service | FL -Property Name,Status        # Format-List
Get-TimeZone | FT StandardName,BaseUtcOffset -AutoSize
Get-Process | FW -Property ID -Column 5       # Format-Wide
```

Méthode : `Get-Command` → `Get-Help` → `Select` (propriétés) → `Where` (valeurs) → `Format-*` **en dernier**.
