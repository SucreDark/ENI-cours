---
tags:
  - "Mise en situation professionnelle : systèmes clients"
---

# Partie 2 – Utilisateurs et environnement

!!! abstract "En bref"
    - Comptes = **1re lettre du prénom + nom** (ex. `rgrimes`) · groupes = **`grp_<service>`**, identiques sous Windows et Linux.
    - Windows : groupes créés en **cmd** (`net localgroup`), en **PowerShell** (`New-LocalGroup`) et en **graphique** (`lusrmgr.msc`).
    - Horaires de connexion : `net user cpeletier /times:L-V,09:00-12:00`.
    - Debian : `groupadd`, `useradd -m -s -c -g -G`, mots de passe en masse avec `chpasswd`.
    - Restrictions Windows par **GPO locale** (`gpedit.msc`) · Vim : `syntax on` + `set number`.

## Ce qui était demandé

### Le personnel (9 employés, 5 services)

| Service | Membres | Compte |
|---|---|---|
| Direction | Rick Grimes | `rgrimes` |
| Commercial | Daryl Dixon, Gabriel Stokes, Maggie Greene | `ddixon`, `gstokes`, `mgreene` |
| Comptabilité | Eugene Porter, Carol Peletier (intérimaire) | `eporter`, `cpeletier` |
| Informatique | moi + mon binôme (administrateurs) | `admin`, `binome` |
| Logistique | Rosita Espinosa, Morgan Jones | `respinosa`, `mjones` |

- Mots de passe selon les **recommandations de l'ANSSI**, qui n'expirent jamais.
- **Windows** : service dans le champ *Description* ; création en **cmd** (direction, comptabilité), en **PowerShell** (informatique, logistique) et en **graphique** (commerciaux).
- Un dossier **Procédures** sur le Bureau de chacun, avec un fichier **Règlement intérieur**.
- Intérimaire : connexion autorisée **de 9h à 12h, du lundi au vendredi**.
- **Debian** : tous les comptes et groupes, `/bin/bash` pour tous **sauf le prestataire en KSH**.
- Stratégie de mot de passe Windows : **12 caractères**, changement **tous les 25 jours**, **complexité activée**.
- Un **2e compte administrateur** créé en cmd · les informaticiens sont **administrateurs**.
- Prestataire : changement de mot de passe **forcé à la 1re connexion** (Windows **et** Debian).
- Restrictions pour les non-administrateurs (Windows) : pas de gravure ni d'accès CD/DVD, pas de `regedit`, fond d'écran imposé, pare-feu toujours actif.
- Debian : dans Vim, commenter les `deb-src` **en une ligne avec `:g/`**, commenter la ligne du DVD, installer le paquet `vim`, coloration syntaxique + numéros de ligne automatiques.

## Ma procédure – Windows

Mots de passe générés et rangés dans **KeePassXC**.

### Groupes

=== "cmd (direction, comptabilité)"

    ```bat
    net localgroup grp_direction /add
    net localgroup grp_comptabilite /add
    ```

=== "PowerShell (informatique, logistique)"

    ```powershell
    New-LocalGroup grp_informatique
    New-LocalGroup grp_logistique
    ```

=== "Graphique (commerciaux)"

    `lusrmgr.msc` → **Groupes** → clic droit *Nouveau groupe* → `grp_commercial`.

### Comptes

Chaque compte a son service dans la description (ex. `comptabilite (intérimaire)`, `informatique (admin)`).

```bat
net user rgrimes MotDePasse /add /fullname:"Rick Grimes" /comment:"direction"
net localgroup grp_direction rgrimes /add
```
```powershell
New-LocalUser -Name respinosa -FullName "Rosita Espinosa" -Description "logistique" -Password (Read-Host -AsSecureString)
Add-LocalGroupMember -Group grp_logistique -Member respinosa
```

!!! note "Ces deux exemples"
    Mon dossier montre le résultat (liste des comptes avec leur description), pas les commandes de création des comptes : ces deux lignes sont la syntaxe type.

### Dossier Procédures pour tout le monde

Dans le Bureau **Public**, il apparaît sur le Bureau de tous les utilisateurs :

```powershell
New-Item -ItemType Directory -Path "C:\Users\Public\Desktop\Procédures"
New-Item -ItemType File -Path "C:\Users\Public\Desktop\Procédures\Règlement intérieur.txt"
```

### Horaires de l'intérimaire

```powershell
net user cpeletier /times:L-V,09:00-12:00
```

### 2e administrateur et informaticiens administrateurs

```bat
net user admin2 MotDePasse /add
net localgroup Administrateurs admin2 /add
net localgroup Administrateurs binome /add
```

### Stratégie de mot de passe

`secpol.msc` → *Stratégies de comptes* → *Stratégie de mot de passe* :

| Stratégie | Valeur |
|---|---|
| Longueur minimale du mot de passe | 12 caractères |
| Durée de vie maximale du mot de passe | 25 jours |
| Le mot de passe doit respecter des exigences de complexité | **Activé** |

### Changement forcé à la 1re connexion (prestataire)

```powershell
net user binome /logonpasswordchg:yes
```

### Restrictions (GPO locale)

`gpedit.msc` → *Configuration utilisateur* → *Modèles d'administration* :

| Paramètre | Emplacement | État |
|---|---|---|
| Papier peint du Bureau | Bureau → Bureau | Activé (chemin de l'image) |
| Empêche l'accès aux outils de modifications du Registre | Système | Activé |
| CD et DVD : refuser l'accès en lecture | Système → Accès au stockage amovible | Activé |
| Supprimer les fonctionnalités de gravure de CD | Composants Windows → Explorateur de fichiers | Activé |

Pour viser seulement les **non-administrateurs** : `mmc` → *Éditeur d'objets de stratégie de groupe* → *Parcourir* → onglet **Utilisateurs** → **Non-administrateurs**.

Pare-feu : vérifier que le **Pare-feu Windows Defender est activé** sur tous les profils.

## Ma procédure – Debian

### Groupes et comptes

```bash
groupadd grp_direction
groupadd grp_commercial
groupadd grp_comptabilite
groupadd grp_informatique
groupadd grp_logistique

useradd -m -s /bin/bash -c "Rosita Espinosa" -g grp_logistique respinosa
useradd -m -s /bin/bash -c "Admin" -g grp_informatique -G sudo admin
useradd -m -s /bin/ksh -c "Binome - admin" -g grp_informatique -G sudo binome
```

| Option | Rôle |
|---|---|
| `-m` | crée le répertoire personnel |
| `-s` | shell de connexion |
| `-c` | commentaire (nom complet) |
| `-g` / `-G` | groupe principal / groupes secondaires |

### Mots de passe en masse

```bash
echo 'rgrimes:MotDePasse' | chpasswd
echo 'ddixon:MotDePasse' | chpasswd
```

!!! warning "Attention au `:`"
    Le format est `login:motdepasse`. J'avais oublié le `:` pour `gstokes` → erreur `chpasswd : ligne 1 : il manque le nouveau mot de passe`.

### Changement forcé à la 1re connexion

```bash
chage -d 0 binome        # ou : passwd -e binome
```

### SSH (connexion à distance)

```bash
apt install openssh-server
systemctl enable --now ssh
```

### Vim

```bash
apt install vim
echo -e "syntax on\nset number" >> /etc/vim/vimrc.local
vim /etc/apt/sources.list
```

Dans Vim, commenter **toutes** les lignes `deb-src` en une commande :

```
:g/^deb-src/s/^/#/
```

Et commenter à la main la ligne du DVD (`#deb cdrom:[Debian GNU/Linux 12 …]`).

!!! warning "Remarques sur mon dossier"
    - **Complexité** : sur ma capture, *exigences de complexité* = **Désactivé**, alors que l'énoncé demande **activé**.
    - **KSH** : seul le **prestataire** doit être en `/bin/ksh` ; j'avais mis mon compte admin en ksh aussi.
    - **Debian, changement forcé** (`chage -d 0`) : il n'apparaît pas dans mon dossier.
    - **vimrc** : la capture montre `/etc/vim/vimrc.local~`. Le bon fichier est `/etc/vim/vimrc.local` (sans `~`), sinon Vim ne le lit pas.
    - **ANSSI** : les comptes admin avaient un mot de passe trop simple.

## Captures de mon dossier

??? example "Voir les captures (24)"

    **Groupes Windows (PowerShell)**

    ![Groupes Windows (PowerShell)](captures/img006.png){ loading=lazy }

    **Groupes Windows (cmd)**

    ![Groupes Windows (cmd)](captures/img007.png){ loading=lazy }

    **Groupe en graphique**

    ![Groupe en graphique](captures/img008.png){ loading=lazy }

    **Dossier Procédures**

    ![Dossier Procédures](captures/img009.png){ loading=lazy }

    **Horaires de l'intérimaire**

    ![Horaires de l'intérimaire](captures/img010.png){ loading=lazy }

    **Stratégie de mot de passe**

    ![Stratégie de mot de passe](captures/img018.png){ loading=lazy }

    **Changement forcé à la 1re connexion**

    ![Changement forcé à la 1re connexion](captures/img019.png){ loading=lazy }

    **GPO : papier peint**

    ![GPO : papier peint](captures/img020.png){ loading=lazy }

    **GPO : registre**

    ![GPO : registre](captures/img021.png){ loading=lazy }

    **GPO : CD/DVD**

    ![GPO : CD/DVD](captures/img022.png){ loading=lazy }

    **GPO : gravure**

    ![GPO : gravure](captures/img023.png){ loading=lazy }

    **Pare-feu actif**

    ![Pare-feu actif](captures/img024.png){ loading=lazy }

    **Groupes Debian**

    ![Groupes Debian](captures/img012.png){ loading=lazy }

    **SSH**

    ![SSH](captures/img015.png){ loading=lazy }

    **SSH activé**

    ![SSH activé](captures/img016.png){ loading=lazy }

    **sources.list commenté**

    ![sources.list commenté](captures/img026.png){ loading=lazy }

    **vimrc**

    ![vimrc](captures/img027.png){ loading=lazy }

    **Paquet vim**

    ![Paquet vim](captures/img028.png){ loading=lazy }

    **Mots de passe dans KeePassXC**

    ![Mots de passe dans KeePassXC](captures/img005.png){ loading=lazy }

    **Comptes Windows**

    ![Comptes Windows](captures/img011.png){ loading=lazy }

    **2e administrateur**

    ![2e administrateur](captures/img017.png){ loading=lazy }

    **Fond d'écran imposé**

    ![Fond d'écran imposé](captures/img025.png){ loading=lazy }

    **Comptes Debian**

    ![Comptes Debian](captures/img013.png){ loading=lazy }

    **Mots de passe avec chpasswd**

    ![Mots de passe avec chpasswd](captures/img014.png){ loading=lazy }

## Exercices

**Exercice 1** : sous Windows, crée `grp_direction` en cmd, `grp_logistique` en PowerShell et `grp_commercial` en graphique.

??? success "Correction"
    ```bat
    net localgroup grp_direction /add
    ```
    ```powershell
    New-LocalGroup grp_logistique
    ```
    `lusrmgr.msc` → Groupes → *Nouveau groupe*.

**Exercice 2** : crée l'utilisateur `eporter` (Eugene Porter, service comptabilité dans la description) et ajoute-le à `grp_comptabilite`, en cmd.

??? success "Correction"
    ```bat
    net user eporter MotDePasse /add /fullname:"Eugene Porter" /comment:"comptabilite"
    net localgroup grp_comptabilite eporter /add
    ```

**Exercice 3** : limite la connexion de `cpeletier` de 9h à 12h du lundi au vendredi, puis vérifie.

??? success "Correction"
    ```bat
    net user cpeletier /times:L-V,09:00-12:00
    net user cpeletier
    ```

**Exercice 4** : mets un dossier `Procédures` avec un fichier `Règlement intérieur.txt` sur le Bureau de **tous** les utilisateurs, en PowerShell.

??? success "Correction"
    ```powershell
    New-Item -ItemType Directory -Path "C:\Users\Public\Desktop\Procédures"
    New-Item -ItemType File -Path "C:\Users\Public\Desktop\Procédures\Règlement intérieur.txt"
    ```

**Exercice 5** : configure la stratégie de mot de passe : 12 caractères, 25 jours, complexité activée.

??? success "Correction"
    `secpol.msc` → Stratégies de comptes → Stratégie de mot de passe → *Longueur minimale* = 12, *Durée de vie maximale* = 25 jours, *Exigences de complexité* = Activé.

**Exercice 6** : force le changement de mot de passe de `binome` à sa prochaine connexion, sous Windows **et** sous Debian.

??? success "Correction"
    ```bat
    net user binome /logonpasswordchg:yes
    ```
    ```bash
    chage -d 0 binome
    ```

**Exercice 7** : interdis `regedit` et le lecteur CD/DVD aux non-administrateurs.

??? success "Correction"
    `mmc` → Éditeur d'objets de stratégie de groupe → Parcourir → Utilisateurs → **Non-administrateurs**.
    Configuration utilisateur → Modèles d'administration → Système → *Empêche l'accès aux outils de modifications du Registre* = Activé ; Système → Accès au stockage amovible → *CD et DVD : refuser l'accès en lecture* = Activé.

**Exercice 8** : sous Debian, crée `grp_commercial` puis `gstokes` (bash, nom complet, groupe principal `grp_commercial`) et donne-lui un mot de passe avec `chpasswd`.

??? success "Correction"
    ```bash
    groupadd grp_commercial
    useradd -m -s /bin/bash -c "Gabriel Stokes" -g grp_commercial gstokes
    echo 'gstokes:MotDePasse' | chpasswd
    ```

**Exercice 9** : crée le prestataire avec le shell KSH et vérifie son shell.

??? success "Correction"
    ```bash
    apt install ksh
    useradd -m -s /bin/ksh -g grp_informatique binome
    grep binome /etc/passwd
    ```

**Exercice 10** : dans Vim, commente toutes les lignes `deb-src` de `/etc/apt/sources.list` en une seule commande, puis active la coloration et les numéros de ligne pour tout le monde.

??? success "Correction"
    ```
    :g/^deb-src/s/^/#/
    ```
    ```bash
    apt install vim
    echo -e "syntax on\nset number" >> /etc/vim/vimrc.local
    ```

**Remise en état** : supprime les comptes et groupes de test (`userdel -r`, `groupdel` / `net user … /delete`, `net localgroup … /delete`) si tu as refait l'exercice sur une autre VM.
