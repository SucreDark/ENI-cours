---
tags:
  - "Mise en situation professionnelle : systèmes clients"
---

# Partie 5 – Installation d'applications

!!! abstract "En bref"
    - **7-Zip silencieux** : `msiexec /i 7z….msi /qn` (aucune fenêtre sauf l'UAC).
    - Client RDP sous Debian qui gère **NLA** : **Remmina** (+ `remmina-plugin-rdp`), pas Vinagre ni freerdp.
    - **Webmin** : administration de Debian par interface web, sur le port **10000** (`https://IP:10000`).

## Ce qui était demandé

- **Windows** : trouver et valider l'installation **silencieuse** de **7-Zip** (aucun assistant, sauf l'alerte UAC).
- **Debian** : se connecter au Windows en **RDP** avec un client graphique des dépôts officiels qui gère **NLA** (Vinagre et freerdp ne le gèrent pas facilement).
- Installer **Webmin** pour administrer une partie du système par le web.

## Ma procédure – 7-Zip silencieux (Windows)

Télécharger la version **.msi** (`7z2606-x64.msi`), puis :

```powershell
Start-Process msiexec -ArgumentList '/i 7z2606-x64.msi /qn /norestart /l*v C:\7zip-install.log' -Wait
Test-Path "C:\Program Files\7-Zip\7z.exe"      # True = installé
```

| Option | Rôle |
|---|---|
| `/i` | installer |
| `/qn` | **aucune interface** (silencieux) |
| `/norestart` | pas de redémarrage |
| `/l*v fichier` | journal détaillé de l'installation |
| `-Wait` | attendre la fin avant de rendre la main |

## Ma procédure – Remmina (Debian)

```bash
apt update && apt install remmina remmina-plugin-rdp remmina-plugin-vnc
```

Remmina → protocole **RDP** → `10.107.200.89` → identifiants du compte autorisé → le bureau du Windows s'affiche.

## Ma procédure – Webmin (Debian)

Une fois installé, on y accède depuis un navigateur :

```
https://10.107.200.90:10000
```

Tableau de bord : système, CPU, mémoire, disques, paquets à mettre à jour…

!!! note "Installation"
    Mon dossier montre Webmin qui tourne (version 2.680) mais pas les commandes d'installation. Webmin n'est pas dans les dépôts Debian : on ajoute son dépôt avec le script officiel du site webmin.com, puis `apt install webmin`.

## Captures de mon dossier

??? example "Voir les captures (5)"

    **MSI 7-Zip**

    ![MSI 7-Zip](captures/img075.png){ loading=lazy }

    **Webmin**

    ![Webmin](captures/img076.png){ loading=lazy }

    **Installation Remmina**

    ![Installation Remmina](captures/img079.png){ loading=lazy }

    **Remmina connecté au Windows**

    ![Remmina connecté au Windows](captures/img078.png){ loading=lazy }

    **Installation silencieuse 7-Zip**

    ![Installation silencieuse 7-Zip](captures/img077.png){ loading=lazy }

## Exercices

**Exercice 1** : installe 7-Zip en silencieux depuis le fichier .msi et vérifie l'installation.

??? success "Correction"
    ```powershell
    Start-Process msiexec -ArgumentList '/i 7z2606-x64.msi /qn /norestart' -Wait
    Test-Path "C:\Program Files\7-Zip\7z.exe"
    ```

**Exercice 2** : que fait l'option `/qn` de `msiexec` ? Et `/l*v` ?

??? success "Correction"
    `/qn` : installation sans aucune interface · `/l*v` : écrit un journal détaillé dans le fichier indiqué.

**Exercice 3** : installe un client RDP graphique sous Debian qui gère l'authentification NLA et connecte-toi au Windows.

??? success "Correction"
    ```bash
    apt install remmina remmina-plugin-rdp
    ```
    Remmina → RDP → IP du Windows → identifiants.

**Exercice 4** : sur quel port et avec quelle adresse accède-t-on à Webmin ?

??? success "Correction"
    Port **10000**, en HTTPS : `https://<IP du Debian>:10000`.
