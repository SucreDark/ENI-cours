---
tags:
  - Fiche mémo
---

# Fiche mémo – GLPI

<div class="fiche-actions" markdown="0"><button class="exo-btn" onclick="window.print()">🖨 Imprimer / PDF</button></div>

!!! info "Fiche générée automatiquement"
    Les « En bref » et les commandes de chaque module de ce cours, rien de plus.

## Module 1 – Présentation et installation de GLPI

- GLPI est une **application web** : il faut un **serveur web avec PHP** et un **SGBD** (MySQL ou MariaDB).
- Linux : **Apache 2** + **PHP** + extensions PHP · base **MariaDB** (`mariadb-server`).
- Sécuriser MariaDB avec `mysql_secure_installation`, puis créer la base `glpidata` et donner les droits.
- Installer l'application : archive décompressée dans `/var/www/`, puis `http://ip/glpi`.

[:octicons-arrow-right-24: Voir le module](../cours/glpi/m01-installation-glpi.md)

## Module 2 – Authentification AD – Habilitations

- **Entité** : segmente les domaines d'administration (une entité par client), cloisonnement étanche sauf **récursivité**.
- **Profil** : type d'interface + droits. **Habilitation** = **profil** + **entité**.
- **Lieux** ≠ **entités** : les lieux placent géographiquement le matériel et les utilisateurs.
- Base de comptes **interne** (BDD) ou **externe** (LDAP, AD, X509, messagerie) via un **serveur d'authentification**.
- **Habilitations dynamiques** : attribuées automatiquement par des **règles** lues à chaque connexion.

[:octicons-arrow-right-24: Voir le module](../cours/glpi/m02-authentification-ad.md)
