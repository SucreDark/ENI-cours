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

## Module 3 – Gestion de parc – Inventaire informatique

- **Inventaire** : recenser et gérer les ressources informatiques de l'entreprise.
- **Plan de nommage** : nomenclature pour identifier et retrouver facilement un équipement (ex. `PC-DIR-202203-012`).
- Éléments d'inventaire : ordinateurs, composants, logiciels et licences, connexions, autres équipements.
- **Cartouches et consommables** : stocks, compatibilité, fin de vie, seuils d'alerte.
- **Centres de données**, **réservations** et **gabarits** (`<PC-DIR-####>`).

| Commande | Rôle |
|---|---|
| `PC` | Type : ordinateur fixe |
| `DIR` | Service : direction |
| `202203` | Achat : mars 2022 |
| `012` | Numéro de l'équipement |
| `` | Délimiteurs du format |
| `#` | Chiffre à incrémenter |
| `\y` | Année sur 2 chiffres |
| `\d` | Jour |

[:octicons-arrow-right-24: Voir le module](../cours/glpi/m03-inventaire.md)

## Module 4 – Assistance – Traitements automatisés des tickets

- **Ticket** : solliciter le centre de services et suivre les interventions (incident ou demande).
- Création : interface anonyme, simplifiée, standard, mail ou téléphone.
- **Gabarit de ticket** : personnalise le formulaire (champs obligatoires, masqués, prédéfinis).
- **Règles métier** : configurent automatiquement les tickets (critères → actions).
- **SLA** (TTO, TTR) et **niveaux d'escalade**. Ordre : catégories → gabarits → SLA → escalade → règles.

[:octicons-arrow-right-24: Voir le module](../cours/glpi/m04-traitements-tickets.md)

## Module 5 – Les bases de MySQL / MariaDB

- **SGBDR** : MySQL et MariaDB. **SQL** : langage d'interrogation des bases de données.
- Une base contient des **tables** (lignes + colonnes).
- Interroger : `SELECT … FROM … WHERE …`, trier avec `ORDER BY`, limiter avec `LIMIT` / `OFFSET`.
- Fonctions d'agrégation : `COUNT`, `MAX`, `MIN`, `SUM`, `AVG`.
- **PK** identifie une ligne, **FK** relie les tables. **INNER JOIN** garde les correspondances.

| Commande | Rôle |
|---|---|
| `mysql -u root -p` | Connexion à MariaDB |
| `SHOW databases;` | Lister les bases |
| `CONNECT glpidata;` | Sélectionner une base |
| `SHOW tables;` | Lister les tables |
| `DROP database glpidata;` | Supprimer une base |
| `INSERT` | Ajouter des données |
| `UPDATE` | Modifier des données |
| `SELECT` | Sélectionner les attributs |
| `*` | Tous les attributs |
| `FROM` | Indique la table |
| `WHERE` | Définir une condition |
| `=` | Égal |
| `<` | Inférieur |
| `>` | Supérieur |
| `<>` ou `!=` | Différent |
| `AND` | ET |
| `OR` | OU |
| `XOR` | OU exclusif |
| `NOT` | NON |
| `( )` | Priorité des conditions |
| `ORDER BY` | Trier les résultats |
| `ASC` | Ordre croissant (par défaut) |
| `DESC` | Ordre décroissant |
| `LIMIT` | Limiter le nombre de résultats |
| `OFFSET` | Ignorer les premières lignes |
| `AS` | Renommer une colonne à l'affichage |
| `COUNT()` | Compter |
| `MAX()` | Valeur maximale |
| `MIN()` | Valeur minimale |
| `SUM()` | Somme |
| `AVG()` | Moyenne |
| `SELECT` | Quoi afficher |
| `FROM` | Table de départ |
| `INNER JOIN` | Table à joindre |
| `ON` | Condition de jointure |
| `WHERE` | Condition de recherche |

[:octicons-arrow-right-24: Voir le module](../cours/glpi/m05-bases-mysql-mariadb.md)

## Module 6 – Présentation des plugins – Inventaire avec FusionInventory

- **Plugin** : extension qui ajoute des fonctionnalités à GLPI sans modifier le logiciel de base.
- Installation **manuelle** (dossier `plugins`) ou par le **Marketplace** (clé d'enregistrement).
- **FusionInventory** : automatise l'inventaire grâce à des **agents** qui communiquent avec le serveur GLPI.
- **Data Injection** : import massif depuis un fichier **.csv**.

[:octicons-arrow-right-24: Voir le module](../cours/glpi/m06-plugins-fusioninventory.md)
