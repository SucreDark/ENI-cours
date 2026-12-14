---
tags:
  - Fiche mémo
---

# Fiche mémo – Utilisation d'une distribution GNU/Linux

<div class="fiche-actions" markdown="0"><button class="exo-btn" onclick="window.print()">🖨 Imprimer / PDF</button></div>

!!! info "Fiche générée automatiquement"
    Les « En bref » et les commandes de chaque module de ce cours, rien de plus.

## Module 1 – Introduction à Unix/Linux

- Linux = **système d'exploitation majeur issu d'Unix**, utilisé surtout en **ligne de commande** (CLI).
- Très présent sur les **serveurs**, les **smartphones** (Android) et les **objets connectés**.
- Au cœur de l'écosystème : le **logiciel libre** (code source disponible, licences GPL, Apache, BSD…).

[:octicons-arrow-right-24: Voir le module](../cours/utilisation-linux/m01-introduction-unix-linux.md)

## Module 2 – Découverte du système d'exploitation Linux

- Le **noyau** (*kernel*) est le programme principal : il gère les ressources et ordonnance les tâches.
- Le **shell** principal des distributions GNU/Linux est **bash**.
- Connexion à distance en **SSH** (PuTTY…), déconnexion avec `exit`, `logout` ou ++ctrl+d++.

| Commande | Rôle |
|---|---|
| `exit` | Compatible avec presque tous les shells |
| `logout` | Disponible sur bash mais pas sur le Bourne shell |

[:octicons-arrow-right-24: Voir le module](../cours/utilisation-linux/m02-decouverte-linux.md)

## Module 3 – Découverte du shell et premières commandes

- **root** = super admin (invite `#`) : on se connecte avec son compte normal, puis on élève ses droits au besoin.
- Une variable se lit avec **`$`** devant son nom (`$HOME`, `$PATH`…).
- Aide : `commande --help`, `man commande`, `help` (commandes internes du shell).

| Commande | Rôle |
|---|---|
| `logname` | Nom de l'utilisateur |
| `id` | Infos de groupes, UID, GID |
| `who` | Utilisateurs connectés |
| `passwd` | Modifier le mot de passe |
| `passwd -S` | Informations sur le mot de passe actuel |
| `date` | Date et heure (modifiable avec un format) |
| `cal` | Affiche le calendrier |
| `tty` | Affiche le nom du terminal |
| `pwd` | Où on est dans les dossiers |
| `%n` | Retour à la ligne |
| `%A` | Le jour (lundi…) |
| `%d` | Le numéro du jour du mois |
| `%B` | Le mois |
| `%Y` | L'année |
| `%H` · `%M` | Heures · minutes |
| `HOME` (ou `~`) | Répertoire de l'utilisateur |
| `HOSTNAME` | Nom de la machine |
| `LANG` | Langue et encodage des caractères |
| `LOGNAME` · `USER` | Nom de l'utilisateur actuel |
| `PATH` | Où se trouvent les commandes et scripts utilisables |
| `PS1` | Formatage du prompt |
| `PWD` | Répertoire actuel |
| `SHELL` | Shell de connexion |
| `/mot` | Rechercher « mot » dans la page |
| `n` · `N` | Occurrence suivante · précédente |
| `h` | Aide interne de man |
| `q` | Quitter |
| `passwd` | Changer son mot de passe (respecter la complexité) |
| `who` | Utilisateurs connectés |
| `who am i` | Depuis quand **je** suis connecté |
| `w -u` | Temps d'inactivité des utilisateurs connectés |
| `who am i --all --heading` / `echo $$` | Numéro de processus de la session |
| `id` | UID, GID et groupes d'appartenance |
| `date +%X` | Juste l'heure |
| `date "+%A %d %B %Y"` | Date au format « lundi 24 septembre 2009 » |
| `cal [mois] [année]` | Calendrier (`cal 1 1900`, `cal 1900`) |
| `exit` | Fermer la session |

[:octicons-arrow-right-24: Voir le module](../cours/utilisation-linux/m03-premieres-commandes.md)

## Module 4 – Fichiers et dossiers sous Linux

- Le répertoire personnel est dans **`$HOME`**.
- `cd` pour se déplacer, `cd ..` pour remonter, `.` = le répertoire actuel.
- Le **FHS** standardise l'arborescence : `/home`, `/etc`, `/var/log`, `/bin`…
- Dossiers : `mkdir` / `rmdir` (vides seulement) · fichiers : `touch`, `mv`, `cp`, `rm` · lister : `ls -l -a -h -d -r -t`.
- Métacaractères : `*` (n'importe quoi), `?` (un seul caractère), `[...]` (un caractère de la liste), `[!...]` (sauf).
- Expressions `?() *() +() @() !()` : activer d'abord **`shopt -s extglob`**.

| Commande | Rôle |
|---|---|
| `cd` | Se déplacer dans les dossiers, un à un ou en écrivant le chemin complet |
| `cd ..` | Remonter au dossier précédent (enchaînable pour remonter plusieurs dossiers : `cd ../..`) |
| `.` | Le répertoire actuel : pour lancer un script (`./monscript.sh`) ou le préciser (`find . -name "*.txt"`) |
| `/home` | Dossiers de tous les utilisateurs, **sauf root** |
| `/root` | Répertoire de l'utilisateur root |
| `/media` | Pour connecter des médias (CD, USB) |
| `/mnt` | Pour connecter des partitions de disques |
| `/bin` | Commandes pour les utilisateurs |
| `/sbin` | Commandes pour root (super-admin) |
| `/opt` | Programmes installés manuellement |
| `/boot` | Fichiers de démarrage |
| `/dev` | Fichiers de liaison des périphériques (disque dur, clavier, écran…) |
| `/etc` | Paramètres du système |
| `/var` | Données variables (sites web, journaux…) |
| `/var/log` | Fichiers de journalisation du système |
| `/lib` | Librairies utiles aux exécutables de `/bin` et `/sbin` |
| `/tmp` | Fichiers temporaires |
| `/proc` | Répertoire virtuel des paramètres du noyau |
| `/sys` | Informations sur les périphériques et pilotes |
| `mkdir ` | Création d'un répertoire |
| `mkdir -v ` | Affiche que la commande a réussi (mode verbeux) |
| `mkdir -p -v /` | Crée un dossier dans lequel on crée un autre dossier (crée les dossiers parents) |
| `rmdir ` | Supprimer un dossier (**vide uniquement**), utilisable de la même manière que `mkdir` |
| `ls -l` | Affiche le format long |
| `ls -a` | Affiche les fichiers cachés du système |
| `ls -h` | Format lisible (tailles) |
| `ls -d` | Traite un répertoire comme un fichier (affiche le dossier, pas son contenu) |
| `ls -r` | Inverse l'ordre d'un tri |
| `ls -t` | Tri par date de modification |
| `ls -R ` | Pour vérifier l'arborescence de nos dossiers |
| `touch ` | Crée un fichier vide ; sur un fichier existant, modifie **uniquement sa date de dernière modification** |
| `mv  ` | Déplacer un fichier |
| `mv -v` | Active le mode verbeux |
| `mv -f` | Force le déplacement sans demande de confirmation |
| `mv -i` | Interactif : demande la confirmation |
| `cp [-fipr]  ` | Copier des fichiers ou dossiers |
| `rm [-frvi] ` | Supprimer un ou plusieurs fichiers (définitivement, pas de corbeille) |
| `cp -r` · `rm -r` | Récursif : vient envelopper tout le contenu de la sélection |
| `rmdir ` | Ne supprime que des dossiers **vides** |
| `?` | Remplace **un seul et unique caractère** (limite la recherche) |
| `[12]` | À cet emplacement : un `1` **ou** un `2` |
| `[0-9]` | À cet emplacement : un chiffre de 0 à 9 |
| `[a-zA-Z]` | Une lettre minuscule ou majuscule (suivi de `*` : la suite du mot) |
| `[!tT]*` ou `[^tT]*` | Les noms qui **ne commencent pas** par `t` ou `T` |
| `'...'` | Banalise **tous** les caractères situés entre les quotes |
| `"..."` | Banalise tous les caractères **sauf** `$`, `\` et ``` (AltGr+7) |
| `$` | Affiche le contenu d'une variable |
| `\` | Banalise le caractère qui le suit : l'affiche sans l'interpréter |
| `$(...)` | Récupère le résultat de la commande entre parenthèses |
| ``...`` | Syntaxe **dépréciée** : utilise le résultat de la commande entre les backquotes |
| `?(...)` | 0 à 1 : optionnel, une seule fois |
| `*(...)` | 0 à N : optionnel, illimité en nombre |
| `+(...)` | 1 à N : au moins une fois |
| `@(...)` | 1 : exactement une fois |
| `!(...)` | L'expression entre parenthèses ne sera **pas présente** |
| `shopt` | Affiche les options (sans argument) |
| `shopt -s ` | Active une option (*set*) |
| `shopt -u ` | Désactive une option (*unset*) |
| `shopt -q ` | Vérifie si une option est activée (*query*) |
| `shopt -s autocd` | Changer de répertoire en tapant juste son nom, sans `cd` |
| `shopt -s histappend` | Ajoute les nouvelles commandes à la suite de l'historique au lieu de le remplacer |
| `shopt -s extglob` | Active les expressions `?() *() +() @() !()` |

[:octicons-arrow-right-24: Voir le module](../cours/utilisation-linux/m04-fichiers-dossiers.md)

## Module 5 – Utiliser des fichiers sous Linux

- Le 1er caractère de `ls -l` donne le **type** : `-` fichier, `d` répertoire, `l` lien symbolique…
- Un fichier = **nom** + **inode** (métadonnées) + **données**.
- Lire : `cat`, `more`, `less`, `head`, `tail`, `wc`.
- Liens : `ln -s` = **symbolique** (raccourci) · `ln` = **physique** (autre nom du même fichier).

| Commande | Rôle |
|---|---|
| `-` | Fichier standard |
| `d` | Répertoire |
| `l` | Lien symbolique |
| `b` | Périphérique de type bloc |
| `c` | Périphérique de type caractère |
| `p` | Tube nommé (*pipe*) |
| `s` | Socket Unix |
| `file ` | Connaître le type de données d'un fichier |
| `ls -i` | Voir le numéro d'**inode** d'un fichier (en début de résultat) |
| `cat ` | Lecture ou interaction avec un document (peut lire plusieurs documents à la suite) |
| `more ` | Lecture d'un fichier page par page |
| `less ` | Lecture page par page, permet aussi des recherches |
| `head ` | Affiche les **10 premières lignes** du document |
| `head -n 4 ` | Choisir le nombre de lignes (ici 4) |
| `tail ` | Pareil, mais lit **la fin** du document |
| `wc ` | Compter les lignes dans un fichier texte |
| `Espace` | Faire défiler une page |
| `e` · `y` | Défiler d'une ligne vers le bas · vers le haut |
| `h` | Accéder à l'aide interne |
| `g` / `gg` · `G` | Aller au début · à la fin du fichier |
| `/mot` | Rechercher « mot » dans le texte affiché |
| `n` | Aller à l'occurrence suivante |
| `q` | Quitter |
| `ln [-s]  ` | Créer un lien : la cible pointe vers le fichier ou dossier source |
| `ln -s  ` | Créer un **lien symbolique** : en gros, la création d'un **raccourci** |
| `ls -l` | Permet ici de voir les liens |
| `ln  ` | Sans le `-s` : crée un **lien physique** |

[:octicons-arrow-right-24: Voir le module](../cours/utilisation-linux/m05-utiliser-fichiers.md)

## Module 6 – Spécificités du shell Bash

- Le **pipe** `|` envoie le résultat d'une commande à la suivante : `ls | grep .txt | wc -l`.
- `grep` cherche du texte (`-i -e -v -n -r -l -s`) · `find` cherche des fichiers, **nativement récursif** (`-type -name -user -group -size -mtime`).
- Actions de `find` : `-print`, `-printf`, `-exec … {} \;`, `-ok`.
- `locate` : recherche rapide dans les noms et chemins des fichiers (pas le contenu).
- **Regex** : modèle de recherche avec règles et caractères spéciaux (`^`, `[A-Z]`, `\d`, `\w`…), utilisé par grep, sed, awk, vi.

| Commande | Rôle |
|---|---|
| `grep -i` | Ignorer la casse (majuscule ou minuscule) |
| `grep -e hello -e coucou` | Rechercher tel ou tel mot quand on en met plusieurs à la suite |
| `grep -v` | Afficher les lignes qui **ne correspondent pas** |
| `grep -n` | Afficher les numéros de ligne |
| `grep -r` | Recherche récursive (cherche aussi dans les sous-dossiers) |
| `grep -l` | Afficher seulement les noms des fichiers qui contiennent le motif |
| `grep -s` | Enlever du visuel les messages d'erreur, identique à `2>/dev/null` |
| `f` | Fichier standard |
| `d` | Fichier de type *directory* (dossier) |
| `l` | Lien symbolique |
| `c` | *Character device* : périphérique caractère (clavier, terminal) |
| `b` | *Block device* : périphérique bloc (disque dur) |
| `p` | *Named pipe* : tube nommé, permet à des processus de communiquer |
| `find -type` | Recherche par type |
| `find -name` | Recherche par nom |
| `find -user` | Recherche des fichiers d'un propriétaire choisi |
| `find -group` | Recherche des fichiers appartenant à tel groupe |
| `find -size` | Recherche en fonction de la taille du fichier |
| `find -mtime` | Recherche par date de modification (`1` = il y a un jour) |
| `find -print` | Affiche le chemin des éléments trouvés |
| `find -printf` | Personnaliser les informations affichées |
| `find -exec` | Exécution automatique de la commande qui suit |
| `find -ok` | Même principe, mais avec une **confirmation** avant |
| `%f` | Nom du fichier |
| `%p` | Chemin complet |
| `%s` | Taille en octets |
| `%u` | Propriétaire |
| `%m` | Permissions |
| `\n` | Nouvelle ligne |
| `\r` | Retour chariot |
| `\t` | Tabulation |
| `\d` | Des chiffres |
| `\D` | Tout sauf des chiffres |
| `\s` | Séparateurs (espace, tabulation) |
| `\S` | Tout sauf des séparateurs |
| `\w` | Tous les caractères alphanumériques et `_` |
| `\W` | Tout sauf alphanumériques et `_` |
| `\` | Seul : banalise les caractères spéciaux |
| `\u` | Change le caractère suivant en majuscule |
| `\U` | Tous les caractères sont changés en majuscules jusqu'à `\E` |
| `\l` | Transforme le caractère en minuscule |
| `\L` | Change en minuscules jusqu'à `\E` |
| `\E` | Termine les séquences `\L` et `\U` |
| `\|` | « Ou » logique |
| `vi` | Éditeur de texte dans le terminal |
| `grep` | Recherche du texte dans des fichiers |
| `sed` | Recherche et remplace du texte automatiquement |
| `awk` | Analyse et traite du texte sous forme de colonnes et de lignes |
| `ed` | Éditeur de texte en ligne de commande, ancien et minimaliste |
| `ex` | Éditeur de texte en mode ligne, lié à vi |
| `sed 's/chat/chien/g' fichier.txt` | Remplace tous les mots « chat » par « chien » |
| `awk '/erreur/ {print $0}' fichier.txt` | Affiche les lignes contenant le mot « erreur » |
| `grep '[[:upper:]]'` | Fait la même chose que `[A-Z]` mais fonctionne dans plus de shells |
| `locate ` | Recherche **rapide** par mot clé dans les **noms et chemins** des fichiers, mais **pas dans leur contenu** |

[:octicons-arrow-right-24: Voir le module](../cours/utilisation-linux/m06-specificites-bash.md)

## Module 7 – Éditer du texte sous Linux

- **Vim** = éditeur natif de Linux (issu de **vi**), 2 modes : **commande** et **insertion** (`a i o A I O` pour entrer, **Échap** pour sortir).
- `:w` enregistrer · `:wq` / `:x` enregistrer et quitter · `:q!` quitter sans enregistrer.
- Supprimer/couper `x dw dd D` · copier `yw yy` · coller `p P` · annuler `u` · refaire `Ctrl+r`.
- Le pouvoir de **G** : `:g/regex/commande` (`s//nouveau/g`, `m n`, `d`).
- Fins de ligne : Linux `\n`, Windows `\r\n` → `dos2unix`, `:set ff=unix`.

| Commande | Rôle |
|---|---|
| `vi -R ` | Ouvrir en lecture seule |
| `vi +n ` | Positionner le curseur à la ligne `n` |
| `vi +/mot ` | Positionner le curseur au mot choisi |
| `←` ou `h` · `↓` ou `j` · `↑` ou `k` · `→` ou `l` | Gauche · bas · haut · droite |
| `w` | Début du prochain mot ou ponctuation |
| `b` | Début du mot précédent ou ponctuation |
| `e` | Fin du prochain mot ou ponctuation |
| `:n` | Se déplacer à la ligne `n` |
| `gg` ou `:0` | Début du fichier |
| `G` ou `:$` | Fin du fichier |
| `0` | Premier caractère de la ligne |
| `^` | Premier caractère du premier mot de la ligne |
| `$` | Dernier caractère de la ligne |
| `%` | Va à la prochaine accolade ou parenthèse |
| `/mot` | Recherche le terme « mot » |
| `n` | Se déplacer vers la prochaine occurrence |
| `N` | Se déplacer vers l'occurrence précédente |
| `:w` | Enregistrer les modifications |
| `:wq` | Enregistrer et quitter Vim |
| `:x` | Autre manière d'enregistrer et quitter |
| `:q` | Quitter un fichier sans modification |
| `:q!` | Quitter en ignorant les modifications |
| `a` | Après le caractère courant |
| `i` | Avant le caractère courant |
| `o` | Au début d'une nouvelle ligne **suivant** l'actuelle |
| `A` | À la fin de la ligne courante |
| `I` | Au début de la ligne courante |
| `O` | Au début d'une nouvelle ligne **précédant** l'actuelle |
| `u` | Annuler la dernière action |
| `Ctrl+r` | Refaire la dernière action annulée |
| `:n` | Passer au prochain fichier ouvert |
| `:N` | Passer au fichier ouvert précédent |
| `:w fichier` | Enregistrer le contenu de l'espace de travail dans « fichier » |
| `:!cmd` | Exécuter la commande du shell `cmd` sans quitter Vim |
| `nx` | Supprimer (couper) le ou les `n` caractères suivants |
| `nX` | Supprimer (couper) le ou les `n` caractères précédents |
| `D` (`nD`) | Supprimer (couper) le reste de la ligne à droite du curseur |
| `ndw` | Supprimer (couper) `n` mots |
| `ndd` | Supprimer (couper) `n` lignes à partir de la ligne courante |
| `np` | Coller `n` fois le contenu du tampon **après** le curseur |
| `nP` | Coller `n` fois le contenu du tampon **avant** le curseur |
| `nyw` | Copier les `n` mots suivant le curseur |
| `nyy` | Copier les `n` lignes suivantes |
| `"lyy` | Copier la ligne courante dans le tampon `l` |
| `"lp` | Coller le contenu du tampon `l` |
| `ncl` | Couper `n` lettres et passer en mode insertion |
| `ncw` | Couper `n` mots et passer en mode insertion |
| `rc` | Remplace le caractère sous le curseur par le caractère `c` |
| `ncc` | Couper `n` lignes et passer en mode insertion |
| `R` | Mode insertion où le texte saisi remplace le texte actuel |
| `:g/mot/d` | Supprimer les lignes contenant « mot » |
| `:15,17 g/mot/d` | Même chose, mais de la ligne 15 à 17 |
| `:g/mot/m 10` | Déplacer les lignes trouvées à la ligne 10 |
| `:30,45 g/recherche ligne/s/recherche modif/nouveau/g` | Syntaxe complète de la substitution |
| `:g/recherche/s//nouveau/g` | Version courte (le `//` reprend la recherche) |
| `:set` | Afficher les options personnalisées |
| `:set all` | Afficher toutes les options disponibles |
| `:set option` | Activer une option |
| `:set option?` | Afficher le statut d'une option |
| `:set nooption` | Désactiver une option |
| `:syntax on` · `:syntax off` | Activer · désactiver la coloration syntaxique |
| `compatible` | Activer le mode compatible vi pour Vim |
| `showmode` | Afficher le mode de travail sur la ligne de commande |
| `autoindent` | Indentation automatique (équivaut à un Tab, multi-espace), utile en programmation / scripting |
| `number` | Afficher les numéros de lignes |
| `ignorecase` | Majuscule ou minuscule ne change pas le résultat |
| `tabstop` | Définir le nombre de caractères d'un Tab (défaut 8) |
| `dos2unix` · `todos` | Commandes pour convertir des fichiers |
| `ffs=unix` (dans `~/.vimrc`) | Visualiser le caractère `^M` |
| `:set ff=unix` | Passer un fichier au format Unix/Linux |

[:octicons-arrow-right-24: Voir le module](../cours/utilisation-linux/m07-editer-texte.md)

## Module 8 – Mécanismes avancés de Linux et Bash

- Processus : `ps -ef`, `kill [-signal] PID`, `pkill nom`, `&` (arrière-plan), `jobs`, `Ctrl+Z`, `bg`, `fg`, `nohup`, `time`.
- Redirections : `>` écrase, `>>` ajoute, `2>` erreurs, `| tee` écran + fichier, `<` entrée depuis un fichier.
- Archiver/compresser avec **`tar`** : `c` créer, `t` lister, `x` extraire, `z` gzip, `j` bzip2, `u` mettre à jour, `v` verbeux, `f` fichier.
- Alias : `alias ll='ls -l'`, `unalias` · Variables : `nom="valeur"`, `$nom`, `export`, `unset`, `$(commande)`.

| Commande | Rôle |
|---|---|
| `ps` | Lister les processus de l'utilisateur (options possibles : `a e f u x`) |
| `ps -ef` | Lister tous les processus en cours |
| `ps -uf` | Visualiser les processus de l'utilisateur sous forme d'arbre |
| `ps -faux` | Visualiser tous les processus sous forme d'arbre |
| `kill [-signal] ` | Tuer un processus en précisant le type d'arrêt |
| `pkill [-signal] ` | Tuer un processus par son nom (ex. `pkill firefox`) |
| `time ` | Visualiser le temps d'exécution d'une commande (ex. `time wc -l Edition`) |
| `commande [opt]  &` | Lancer une commande en **arrière-plan** (`&` en fin de ligne) |
| `jobs [-l]` | Visualiser les processus en arrière-plan (`-l` : afficher leurs PID) |
| `nohup ` | Détacher le processus du terminal où il est lancé : il n'est pas arrêté à la fermeture du terminal |
| `SIGTERM` | Envoie une instruction au processus pour qu'il se **termine proprement** (par défaut si on ne précise rien) |
| `SIGINT` | Signal d'**interruption** (équivalent à `Ctrl+C` dans un terminal) |
| `SIGHUP` | Signal d'arrêt de **session terminal** |
| `SIGKILL` | Arrêt **inconditionnel** : tue directement le processus |
| `Ctrl+Z` | Stopper (suspendre) le processus au premier plan |
| `bg 1` | Le relancer en arrière-plan |
| `jobs` | Regarder s'il est bien lancé |
| `fg 1` | Le remettre au premier plan |
| `commande > fichier.txt` | Enregistrer la sortie standard : **écraser** le contenu du fichier |
| `commande >> fichier.txt` | Enregistrer la sortie standard : **ajouter** au contenu du fichier |
| `commande 2> errors.log` | Enregistrer la sortie d'**erreur** : écraser le fichier |
| `commande 2>> errors.log` | Enregistrer la sortie d'erreur : ajouter au fichier |
| `commande \| tee [-a] fichier.txt` | **Doubler** la sortie standard : à l'écran **et** dans un fichier |
| `commande < fichiersource.txt` | Rediriger le flux d'**entrée** depuis un fichier (ex. `wall < modeles/warning.txt`) |
| `tar -c` | Créer une archive |
| `tar -t` | Lister le contenu |
| `tar -x` | Extraire le contenu |
| `tar -z` | Préciser la compression avec gzip |
| `tar -j` | Préciser la compression avec bzip2 |
| `tar -u` | Mettre à jour une archive |
| `tar -v` | Activer le mode verbeux |
| `tar -f` | Préciser le nom du fichier |
| `alias ll='ls -l'` | Créer un alias |
| `unalias rm` | Supprimer un alias |
| `prenom="Romain"` puis `echo $prenom` | Créer une variable |
| `export prenom` | Exporter une variable (visible dans un sous-shell : `bash` puis `echo $prenom`) |
| `export departement="comptabilité"` | Créer une variable d'environnement |
| `unset departement` | Détruire une variable |
| `heure=$(date +%Hh%M)` puis `echo $heure` | Variable contenant le résultat d'une commande |

[:octicons-arrow-right-24: Voir le module](../cours/utilisation-linux/m08-mecanismes-avances.md)
