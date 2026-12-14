---
tags:
  - GLPI
---

# Module 1 – Présentation et installation de GLPI

!!! abstract "En bref"
    - GLPI est une **application web** : il faut un **serveur web avec PHP** et un **SGBD** (MySQL ou MariaDB).
    - Linux : **Apache 2** + **PHP** + extensions PHP · base **MariaDB** (`mariadb-server`).
    - Sécuriser MariaDB avec `mysql_secure_installation`, puis créer la base `glpidata` et donner les droits.
    - Installer l'application : archive décompressée dans `/var/www/`, puis `http://ip/glpi`.

## 1. Installation : serveur web

- **Application web** : GLPI nécessite un serveur web avec le **moteur PHP**.
- **Linux** : Apache 2 · **Windows** : IIS avec PHP ou Nginx avec PHP.
- **Installation sous Linux** : paquets `apache2` (version 2.4) et `php7.4`.

**Extensions PHP obligatoires / recommandées :**

| | | | |
|---|---|---|---|
| `php-mysql` | `php-ldap` | `php-bz2` | `php-curl` |
| `php-mbstring` | `php-xmlrpc` | `php-apcu-bc` | `php-gd` |
| `php-xml` | `php-imap` | `php-intl` | `php-zip` |
| `php-cas` | | | |

## 2. Installation : serveur de base de données

GLPI a besoin de **stocker des informations en base de données**. Pour cela, il utilise un **SGBD** (Système de Gestion de Base de Données).

- SGBD pris en charge par GLPI : **MySQL** et **MariaDB**.
- Installation de MariaDB : paquet `mariadb-server`.

## 3. Fonctionnement : serveur de base de données

Les composants du serveur GLPI travaillent dans cet ordre :

1. L'utilisateur saisit l'**URL de GLPI**.
2. Le **serveur web** (Apache) va exécuter du PHP : il le transfère à la **couche PHP**.
3. **PHP se connecte à la base de données** en utilisant un utilisateur de la base de données.
4. Puis il **retransfère à Apache**, pour que l'utilisateur ait les informations demandées (**interface graphique**).

## 4. Sécurisation : serveur de base de données

### Installation de MariaDB

Sous Linux :

```bash
apt install mariadb-server mariadb-client
```

Puis lancement de :

```bash
mysql_secure_installation
```

| Question | Réponse | Rôle |
|---|---|---|
| Change the root password? [Y/n] | `n` | Mot de passe pour l'utilisateur root dans MySQL |
| Remove anonymous users? [Y/n] | `Y` | Ne permettre l'accès à MariaDB que pour root |
| Disallow root login remotely? [Y/n] | `Y` | Empêcher un accès distant à MariaDB |
| Remove test database and access to it? [Y/n] | `Y` | Supprimer la base de données de test |
| Reload privilege tables now? [Y/n] | `Y` | Recharger MariaDB avec cette nouvelle configuration |

### Paramétrage du serveur de base de données MariaDB

Connexion au shell du SGBD MariaDB :

```bash
mysql -u root -p
```

Création d'une base de données :

```sql
create database glpidata;
```

Affectation des droits à l'utilisateur root de MariaDB :

```sql
grant all privileges on glpidata.* to root@localhost identified by 'MotDePasse';
```

!!! warning "Attention"
    Toutes les commandes MySQL doivent se terminer par un **point-virgule**.

## 5. Installation : application GLPI

Récupération de l'**archive** sur le site, puis **décompression à la racine** (`/var/www/`), puis installation depuis le web : `http://ip/glpi`.

## Exercices

**Exercice 1** : de quoi GLPI a-t-il besoin pour fonctionner ? Cite les 2 SGBD pris en charge.

??? success "Correction"
    D'un serveur web avec le moteur PHP et d'un SGBD pour stocker ses informations. SGBD : MySQL et MariaDB.

**Exercice 2** : quel serveur web sous Linux ? Et sous Windows ?

??? success "Correction"
    Linux : Apache 2 · Windows : IIS avec PHP ou Nginx avec PHP.

**Exercice 3** : cite 5 extensions PHP obligatoires ou recommandées pour GLPI.

??? success "Correction"
    php-mysql, php-mbstring, php-xml, php-cas, php-ldap, php-xmlrpc, php-imap, php-bz2, php-apcu-bc, php-intl, php-curl, php-gd, php-zip.

**Exercice 4** : remets dans l'ordre : PHP se connecte à la base, l'utilisateur saisit l'URL, Apache affiche l'interface, le serveur web transfère à la couche PHP.

??? success "Correction"
    L'utilisateur saisit l'URL → le serveur web transfère à la couche PHP → PHP se connecte à la base → retour à Apache, qui affiche l'interface graphique.

**Exercice 5** : installe MariaDB (serveur et client) puis lance la sécurisation.

??? success "Correction"
    ```bash
    apt install mariadb-server mariadb-client
    mysql_secure_installation
    ```

**Exercice 6** : pendant `mysql_secure_installation`, que réponds-tu pour supprimer les utilisateurs anonymes, interdire root à distance et supprimer la base de test ? À quoi sert chaque réponse ?

??? success "Correction"
    `Y` aux trois : seul root peut accéder à MariaDB, pas d'accès distant à MariaDB, plus de base de test. Puis `Y` pour recharger les tables de privilèges.

**Exercice 7** : connecte-toi à MariaDB en root, crée la base `glpidata` et donne tous les droits dessus à root en local.

??? success "Correction"
    ```bash
    mysql -u root -p
    ```
    ```sql
    create database glpidata;
    grant all privileges on glpidata.* to root@localhost identified by 'MotDePasse';
    ```
    Sans oublier le **point-virgule** à la fin de chaque commande.

**Exercice 8** : où décompresse-t-on l'archive GLPI ? Quelle adresse ouvre-t-on ensuite ?

??? success "Correction"
    À la racine du serveur web, `/var/www/`, puis `http://ip/glpi` dans le navigateur.
