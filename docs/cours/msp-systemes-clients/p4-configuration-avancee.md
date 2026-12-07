---
tags:
  - "Mise en situation professionnelle : systèmes clients"
---

# Partie 4 – Configuration avancée

!!! abstract "En bref"
    - GRUB : `GRUB_TIMEOUT=2` dans `/etc/default/grub` puis **`update-grub`**.
    - Swap de 1 Go dans l'espace libre : `fdisk` (type **82**) → `partprobe` → `mkswap` → `swapon` → ligne **UUID** dans `/etc/fstab`.
    - Mises à jour : `apt update && apt upgrade` · vérifier avec `apt list --upgradable`.
    - Windows : **Bureau à distance** activé avec **NLA**, binôme autorisé, port **3389** (`netstat -an | findstr 3389`).

## Ce qui était demandé

- **Debian** (snapshot avant) :
    - menu **GRUB** affiché seulement **2 secondes** ;
    - **swap de 1 Go** définitif, dans l'**espace restant du 1er disque** ;
    - mettre à jour **tous les paquets**.
- **Windows** :
    - activer le **Bureau à distance** avec **authentification au niveau du réseau (NLA)** et autoriser le compte du binôme ;
    - vérifier le port RDP avec **`netstat -an`** ;
    - le binôme teste la connexion.

## Ma procédure – Debian

### GRUB en 2 secondes

```bash
vim /etc/default/grub
```
```
GRUB_DEFAULT=0
GRUB_TIMEOUT=2
```
```bash
update-grub
```

Au redémarrage : *L'entrée sélectionnée sera exécutée automatiquement dans 2 s.*

### Swap de 1 Go

```bash
fdisk /dev/sda
```
```
n          → nouvelle partition
p          → primaire (partition 4)
Entrée     → premier secteur par défaut
+1G        → taille
t          → changer le type
4          → partition 4
82         → Linux swap
p          → vérifier
w          → écrire
```
```bash
partprobe /dev/sda        # faire relire la table de partitions sans redémarrer
mkswap /dev/sda4
swapon /dev/sda4
blkid /dev/sda4           # récupérer l'UUID
vim /etc/fstab
```
```
UUID=2873e851-...   none   swap   sw   0   0
```

Vérification après un redémarrage :

```bash
swapon --show
```
```
NAME      TYPE       SIZE
/dev/sda5 partition  243M
/dev/sda4 partition  1024M
```

### Mises à jour

```bash
apt update && apt upgrade
apt list --upgradable     # plus rien à mettre à jour
```

## Ma procédure – Windows

**Paramètres** → *Système* → **Bureau à distance** → **Activé** :

- cocher **Exiger que les appareils utilisent l'authentification au niveau du réseau (NLA)** ;
- *Utilisateurs du Bureau à distance* → ajouter le compte du **binôme**.

Vérifier que le pare-feu laisse passer RDP :

```powershell
Get-NetFirewallRule -DisplayGroup "Bureau à distance" | Select DisplayName, Enabled
```

Vérifier le port (après un redémarrage) :

```powershell
netstat -an | findstr 3389
```
```
TCP    0.0.0.0:3389    0.0.0.0:0    LISTENING
```

Test : le binôme lance `mstsc` → `10.107.200.89`.

## Captures de mon dossier

??? example "Voir les captures (13)"

    **GRUB à 2 s**

    ![GRUB à 2 s](captures/img062.png){ loading=lazy }

    **/etc/default/grub**

    ![/etc/default/grub](captures/img064.png){ loading=lazy }

    **Édition de grub**

    ![Édition de grub](captures/img065.png){ loading=lazy }

    **update-grub**

    ![update-grub](captures/img063.png){ loading=lazy }

    **Partition swap avec fdisk**

    ![Partition swap avec fdisk](captures/img066.png){ loading=lazy }

    **mkswap / swapon**

    ![mkswap / swapon](captures/img068.png){ loading=lazy }

    **Ligne fstab de la swap**

    ![Ligne fstab de la swap](captures/img067.png){ loading=lazy }

    **swapon --show**

    ![swapon --show](captures/img069.png){ loading=lazy }

    **Mises à jour**

    ![Mises à jour](captures/img070.png){ loading=lazy }

    **Règles pare-feu RDP**

    ![Règles pare-feu RDP](captures/img071.png){ loading=lazy }

    **Bureau à distance + NLA**

    ![Bureau à distance + NLA](captures/img072.png){ loading=lazy }

    **netstat port 3389**

    ![netstat port 3389](captures/img073.png){ loading=lazy }

    **Connexion RDP du binôme**

    ![Connexion RDP du binôme](captures/img074.png){ loading=lazy }

## Exercices

**Exercice 1** : réduis l'affichage du menu GRUB à 2 secondes.

??? success "Correction"
    ```bash
    vim /etc/default/grub     # GRUB_TIMEOUT=2
    update-grub
    ```

**Exercice 2** : pourquoi faut-il lancer `update-grub` après avoir modifié `/etc/default/grub` ?

??? success "Correction"
    `/etc/default/grub` n'est que le fichier de réglages : `update-grub` régénère la vraie configuration lue au démarrage (`/boot/grub/grub.cfg`).

**Exercice 3** : crée une partition de swap de 1 Go dans l'espace libre de `sda`, active-la et rends-la permanente.

??? success "Correction"
    ```bash
    fdisk /dev/sda            # n, p, Entrée, +1G, t, 4, 82, w
    partprobe /dev/sda
    mkswap /dev/sda4
    swapon /dev/sda4
    blkid /dev/sda4
    vim /etc/fstab            # UUID=...  none  swap  sw  0  0
    ```

**Exercice 4** : vérifie les swaps actives, puis redémarre et vérifie à nouveau.

??? success "Correction"
    ```bash
    swapon --show
    reboot
    swapon --show
    ```

**Exercice 5** : mets à jour tout le système, puis vérifie qu'il ne reste rien.

??? success "Correction"
    ```bash
    apt update && apt upgrade
    apt list --upgradable
    ```

**Exercice 6** : active le Bureau à distance avec NLA, autorise un utilisateur et vérifie le port d'écoute.

??? success "Correction"
    Paramètres → Système → Bureau à distance → Activé + NLA coché → *Utilisateurs du Bureau à distance* → ajouter l'utilisateur.
    ```powershell
    netstat -an | findstr 3389
    ```

**Remise en état** : si tu as fait la swap sur une VM de test, retire la ligne de `/etc/fstab`, `swapoff /dev/sda4`, puis supprime la partition avec `fdisk`.
