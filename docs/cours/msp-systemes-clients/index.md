---
tags:
  - Terminé
---

# Mise en situation professionnelle : systèmes clients

<span class="statut termine">Terminé</span> · :material-calendar: 30/11 → 04/12/2026

!!! tip "Où j'en suis"
    MSP **terminée** ✅ (7 parties). Prochain cours : **Sensibilisation ITIL et Gestion de parc** (07/12).

Installer et configurer pas à pas deux postes clients en VM (VMware Workstation), un **Windows** et un **Debian**, en binôme, en rédigeant une **procédure** de tout ce qu'on fait.

!!! abstract "Comment sont faites ces pages"
    Chaque partie contient : **ce qui était demandé** (résumé de l'énoncé), **ma procédure** (les commandes de mon dossier MSP, recopiées en texte), des **remarques** quand quelque chose est à corriger, puis des **exercices** pour refaire la partie sans regarder.
    Les mots de passe et noms personnels sont remplacés : `admin` = mon compte administrateur, `binome` = le compte du binôme, `XX` = mes initiales.

## Les 7 parties

| Partie | Contenu |
|---|---|
| [Partie 1 – Installation des systèmes](p1-installation-systemes.md) | VM, partitionnement Debian, tableau récapitulatif |
| [Partie 2 – Utilisateurs et environnement](p2-utilisateurs-environnement.md) | Groupes, comptes, stratégie de mot de passe, GPO locales, Vim |
| [Partie 3 – Stockage et ressources](p3-stockage-ressources.md) | DISKPART, partitions ext4/xfs, /home, /services, NTFS, partage caché, imprimantes |
| [Partie 4 – Configuration avancée](p4-configuration-avancee.md) | GRUB, swap, mises à jour, Bureau à distance (RDP + NLA) |
| [Partie 5 – Installation d'applications](p5-installation-applications.md) | 7-Zip silencieux, Remmina, Webmin |
| [Partie 6 – Sauvegarde et restauration](p6-sauvegarde-restauration.md) | tar + cron + scp, image système, sauvegarde planifiée, points de restauration |
| [Partie 7 – Pour aller plus loin](p7-pour-aller-plus-loin.md) | /var/log déplacé, montage CIFS, fichier d'échange, LVM sur /opt, Excel |

## Mon dossier complet

[:material-file-word: Télécharger mon dossier MSP (Word)](dossier-msp-systemes-clients.docx){ .md-button }

Le dossier d'origine, complet. Les captures sont aussi dans chaque partie, rubrique « Captures de mon dossier ».

## Les machines

| | Windows | Debian |
|---|---|---|
| Nom | `Win11-XX` | `Deb12-XX` |
| Système | Windows 11 Pro (énoncé : Windows 10) | Debian 12 (énoncé : Debian 10) |
| Adresse IP | 10.107.200.89 | 10.107.200.90 |
| Processeurs | 2 | 1 |
| Mémoire | 4 Go | 2 Go |
| Disques | 64 Go + 40 Go (+ 60 Go en partie 6) | 20 Go + 40 Go (+ 2 × 20 Go en partie 7) |
| Réseau | Bridged | Bridged |

## Faire sa procédure : l'outil PSR

L'énoncé demande un document de procédure (styles, titres, **sommaire**). Pour les captures, l'outil **PSR** (Enregistreur d'actions) :

1. ++win+r++ → `psr`
2. Paramètres : un dossier pour les captures, **200 captures** minimum.
3. *Démarrer l'enregistrement* (on peut ajouter des commentaires), puis *Arrêter*.
4. Ouvrir le fichier, décompresser, vérifier, puis copier les captures dans la procédure.
