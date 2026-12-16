---
tags:
  - GLPI
---

# Module 5 – Les bases de MySQL / MariaDB

!!! abstract "En bref"
    - **SGBDR** : MySQL et MariaDB. **SQL** : langage d'interrogation des bases de données.
    - Une base contient des **tables** (lignes + colonnes).
    - Interroger : `SELECT … FROM … WHERE …`, trier avec `ORDER BY`, limiter avec `LIMIT` / `OFFSET`.
    - Fonctions d'agrégation : `COUNT`, `MAX`, `MIN`, `SUM`, `AVG`.
    - **PK** identifie une ligne, **FK** relie les tables. **INNER JOIN** garde les correspondances.

## 1. Les bases de données

| Sigle | Signification |
|---|---|
| **SGBD** | Système de Gestion de Bases de Données |
| **SGBDR** | SGBD **Relationnel** |
| **SQL** | *Structured Query Language* : langage d'interrogation des bases de données |
| **MCD** | Modèle Conceptuel de Données : conception de la structure avant sa création |

**MySQL** et **MariaDB** sont des SGBDR. MariaDB est une alternative **open source** à MySQL créée en **2009**.

SQL analyse une requête **globalement**, contrairement à Bash qui fonctionne de manière **séquentielle**.

## 2. Structure d'une base de données

```mermaid
flowchart TB
    A(["Base de données"]) --> B(["Table clients"])
    A --> C(["Table achats"])
    classDef violet fill:#b388ff22,stroke:#b388ff,stroke-width:2px
    class A,B,C violet
```

Exemple : **table clients**

| ID | Prénom | Ville | Âge |
|---|---|---|---|
| 1 | Fred | Stockholm | 45 |
| 2 | François | Pyongyang | 26 |

## 3. Commandes de base

| Commande | Rôle |
|---|---|
| `mysql -u root -p` | Connexion à MariaDB |
| `SHOW databases;` | Lister les bases |
| `CONNECT glpidata;` | Sélectionner une base |
| `SHOW tables;` | Lister les tables |
| `DROP database glpidata;` | Supprimer une base |
| `INSERT` | Ajouter des données |
| `UPDATE` | Modifier des données |

!!! danger "Attention"
    `DROP` est une commande **destructive**.

## 4. Interrogation des données

### SELECT et WHERE

| Mot-clé | Rôle |
|---|---|
| `SELECT` | Sélectionner les attributs |
| `*` | Tous les attributs |
| `FROM` | Indique la table |
| `WHERE` | Définir une condition |

```sql
SELECT * FROM clients;
-- Afficher toutes les données

SELECT Nom, Ville FROM clients;
-- Affiche uniquement les noms et villes

SELECT Prénom, Nom FROM clients WHERE Ville='Caen';
-- Afficher les clients habitant à Caen
```

### Opérateurs de comparaison

| Opérateur | Rôle | Opérateur | Rôle |
|---|---|---|---|
| `=` | Égal | `<=>` | Égalité compatible avec NULL |
| `<` | Inférieur | `>=` | Supérieur ou égal |
| `>` | Supérieur | `<=` | Inférieur ou égal |
| `<>` ou `!=` | Différent | | |

### Combinaison de critères

| Opérateur | Rôle |
|---|---|
| `AND` | ET |
| `OR` | OU |
| `XOR` | OU exclusif |
| `NOT` | NON |
| `( )` | Priorité des conditions |

```sql
SELECT Prénom, Nom FROM clients
WHERE ID >= 2 AND Ville='Caen';
```

### Valeur NULL

- `IS NULL` : valeur **non renseignée** ;
- `IS NOT NULL` : valeur **renseignée**.

```sql
SELECT Prénom, Nom FROM clients
WHERE Age IS NULL;
```

## 5. Traitement des résultats

| Mot-clé | Rôle |
|---|---|
| `ORDER BY` | Trier les résultats |
| `ASC` | Ordre croissant (par défaut) |
| `DESC` | Ordre décroissant |
| `LIMIT` | Limiter le nombre de résultats |
| `OFFSET` | Ignorer les premières lignes |
| `AS` | Renommer une colonne à l'affichage |

```sql
SELECT Prénom FROM clients ORDER BY Age, Nom;
-- Trier par âge puis par nom

SELECT Prénom FROM clients ORDER BY Age LIMIT 2 OFFSET 1;
-- Afficher deux résultats en ignorant le premier

SELECT Prénom AS Firstname FROM clients;
-- Utilisation d'un alias
```

## 6. Fonctions d'agrégation

| Fonction | Rôle |
|---|---|
| `COUNT()` | Compter |
| `MAX()` | Valeur maximale |
| `MIN()` | Valeur minimale |
| `SUM()` | Somme |
| `AVG()` | Moyenne |

```sql
SELECT AVG(Age) FROM clients;
```

!!! danger "Attention"
    `COUNT(Age)` ne compte pas les valeurs **NULL**, contrairement à `COUNT(*)` qui compte **toutes les lignes**.

## 7. Les clés

| Clé | Fonction |
|---|---|
| **Primary Key (PK)** | Identifier une ligne de manière **unique** |
| **Foreign Key (FK)** | Relier plusieurs tables et garantir leur **intégrité** |

Une clé primaire est **unique** et ne peut **pas être NULL**.

<div style="text-align:center" markdown="0">
<svg viewBox="0 0 520 368" width="520" style="max-width:100%" role="img" aria-label="Relation PK vers FK entre la table client et la table achat" font-size="15" fill="currentColor">
<rect x="8" y="8" width="504" height="352" rx="22" fill="none" stroke="#b388ff" stroke-width="2"/>
<text x="30" y="42" font-weight="bold">Table client</text>
<rect x="26" y="56" width="70" height="22" rx="3" fill="#ffb74d" fill-opacity=".5"/>
<text x="30" y="72">ID (PK)</text>
<text x="230" y="72">Prénom</text>
<text x="30" y="100">1</text>
<text x="230" y="100">Fred</text>
<rect x="26" y="112" width="20" height="22" rx="3" fill="#ffb74d" fill-opacity=".5"/>
<text x="30" y="128">4</text>
<text x="230" y="128">Yann</text>
<path d="M40 136 V160 H395 V200" fill="none" stroke="#ffb74d" stroke-width="5"/>
<path d="M387 198 L395 212 L403 198 Z" fill="#ffb74d"/>
<rect x="146" y="172" width="150" height="22" rx="3" fill="#ffb74d" fill-opacity=".5"/>
<text x="150" y="188">Relation PK → FK</text>
<text x="30" y="236" font-weight="bold">Table achat</text>
<text x="30" y="266">ID (PK)</text>
<text x="150" y="266">Nom</text>
<rect x="336" y="250" width="130" height="22" rx="3" fill="#ffb74d" fill-opacity=".5"/>
<text x="340" y="266">ID_client (FK)</text>
<text x="30" y="294">1</text>
<text x="150" y="294">Overwatch</text>
<rect x="386" y="278" width="20" height="22" rx="3" fill="#ffb74d" fill-opacity=".5"/>
<text x="390" y="294">4</text>
<text x="30" y="322">2</text>
<text x="150" y="322">Minecraft</text>
<text x="390" y="322">1</text>
<text x="30" y="350">3</text>
<text x="150" y="350">Mario Kart</text>
<rect x="386" y="334" width="20" height="22" rx="3" fill="#ffb74d" fill-opacity=".5"/>
<text x="390" y="350">4</text>
</svg>
</div>

## 8. Les jointures

**Jointure** : association de plusieurs tables dans une même requête.

**INNER JOIN** : jointure **interne**, conserve **uniquement les correspondances** entre les deux tables.

<div style="text-align:center" markdown="0">
<svg viewBox="0 0 260 170" width="300" role="img" aria-label="INNER JOIN : intersection de A et B">
  <circle cx="100" cy="75" r="65" fill="#64b5f6" fill-opacity=".35" stroke="currentColor"/>
  <circle cx="160" cy="75" r="65" fill="#fdd835" fill-opacity=".35" stroke="currentColor"/>
  <text x="70" y="82" font-size="22" fill="currentColor" text-anchor="middle">A</text>
  <text x="130" y="81" font-size="15" fill="currentColor" text-anchor="middle" font-weight="bold">A∩B</text>
  <text x="190" y="82" font-size="22" fill="currentColor" text-anchor="middle">B</text>
  <text x="130" y="165" font-size="15" fill="currentColor" text-anchor="middle">INNER JOIN</text>
</svg>
</div>

Exemple : afficher les jeux achetés par Yann.

```sql
SELECT achat.nom
FROM achat
INNER JOIN client
ON client.id = achat.id_client
WHERE client.Prénom = 'Yann';
```

| Mot-clé | Rôle |
|---|---|
| `SELECT` | Quoi afficher |
| `FROM` | Table de départ |
| `INNER JOIN` | Table à joindre |
| `ON` | Condition de jointure |
| `WHERE` | Condition de recherche |

## Exercices

Les exercices utilisent les tables **client** et **achat** du cours.

**Exercice 1** : que signifient SGBDR, SQL et MCD ?

??? success "Correction"
    **SGBDR** : Système de Gestion de Bases de Données Relationnelle. **SQL** : *Structured Query Language*, langage d'interrogation des bases de données. **MCD** : Modèle Conceptuel de Données, conception de la structure avant sa création.

**Exercice 2** : quelle différence entre la façon dont SQL et Bash traitent une requête ?

??? success "Correction"
    SQL analyse la requête **globalement**, Bash fonctionne de manière **séquentielle**.

**Exercice 3** : connecte-toi à MariaDB, liste les bases, sélectionne `glpidata` puis liste ses tables.

??? success "Correction"
    ```bash
    mysql -u root -p
    ```
    ```sql
    SHOW databases;
    CONNECT glpidata;
    SHOW tables;
    ```

**Exercice 4** : affiche le prénom et la ville de tous les clients.

??? success "Correction"
    ```sql
    SELECT Prénom, Ville FROM clients;
    ```

**Exercice 5** : affiche les clients de plus de 30 ans qui n'habitent pas à Caen.

??? success "Correction"
    ```sql
    SELECT * FROM clients WHERE Age > 30 AND Ville <> 'Caen';
    ```

**Exercice 6** : affiche les clients dont l'âge n'est pas renseigné.

??? success "Correction"
    ```sql
    SELECT Prénom, Nom FROM clients WHERE Age IS NULL;
    ```

**Exercice 7** : affiche les prénoms du plus âgé au plus jeune, en ne gardant que les 3 premiers.

??? success "Correction"
    ```sql
    SELECT Prénom FROM clients ORDER BY Age DESC LIMIT 3;
    ```

**Exercice 8** : affiche la colonne `Ville` renommée en `City`.

??? success "Correction"
    ```sql
    SELECT Ville AS City FROM clients;
    ```

**Exercice 9** : affiche l'âge maximal des clients, puis le nombre total de lignes de la table.

??? success "Correction"
    ```sql
    SELECT MAX(Age) FROM clients;
    SELECT COUNT(*) FROM clients;
    ```
    `COUNT(*)` compte toutes les lignes, alors que `COUNT(Age)` ignorerait les âges NULL.

**Exercice 10** : vrai ou faux ? Une clé primaire peut être NULL si la ligne n'est pas encore complète.

??? success "Correction"
    **Faux.** Une clé primaire est **unique** et ne peut **pas être NULL**.

**Exercice 11** : dans la table achat, quelle colonne est la clé étrangère et vers quoi pointe-t-elle ?

??? success "Correction"
    `ID_client (FK)`, qui pointe vers l'`ID (PK)` de la table client.

**Exercice 12** : affiche les jeux achetés par Fred.

??? success "Correction"
    ```sql
    SELECT achat.nom
    FROM achat
    INNER JOIN client
    ON client.id = achat.id_client
    WHERE client.Prénom = 'Fred';
    ```
    Résultat : Minecraft.

**Exercice 13** : pourquoi faut-il être prudent avec `DROP database glpidata;` ?

??? success "Correction"
    `DROP` est **destructif** : la base GLPI entière est supprimée.
