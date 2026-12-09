---
tags:
  - Sensibilisation ITIL et Gestion de parc
---

# Module 5 – Découverte de GLPI

!!! abstract "En bref"
    - **GLPI** = *Gestionnaire Libre de Parc Informatique* : logiciel libre (licence **GPL**) pour gérer un **parc informatique** et un **centre de services**.
    - **ITSM** = *Information Technology Service Management* : GLPI est conforme aux pratiques ITIL.
    - 2 interfaces : **simplifiée** (utilisateurs finaux) et **standard** (techniciens et administrateurs).
    - 4 recherches : **rapide**, **multicritères**, **avancée** (`^`, `$`, `NULL`…), **sauvegardée**.
    - Menu **Parc**, **modification massive**, **fiche élément**.

## 1. Présentation de GLPI

**GLPI** : *Gestionnaire Libre de Parc Informatique*.

GLPI est un **logiciel libre** permettant de gérer un **parc informatique** et un **centre de services** (support informatique).

| Caractéristique | Valeur |
|---|---|
| Type | Logiciel libre |
| Licence | GPL |
| Fonction | Gestion de parc et centre de services |
| ITSM | Conforme aux pratiques ITIL |
| Langues | Plusieurs langues disponibles |
| Extensions | Plug-ins disponibles |
| Installation | Windows et Linux |
| Utilisation | Petits et grands systèmes d'information |

**ITSM** : *Information Technology Service Management*. C'est la **gestion des services informatiques**. GLPI permet notamment d'organiser le **support** et la **gestion du matériel** selon une approche compatible avec ITIL.

## 2. Fonctionnalités de gestion de parc

GLPI permet de **centraliser** les informations relatives au matériel informatique.

| Fonctionnalités principales | Autres fonctionnalités |
|---|---|
| Inventaire matériel | Vue détaillée et connexions |
| Composants internes | Historique des éléments |
| Cartographie réseau | Systèmes d'exploitation |
| Cycle de vie | Réservation de matériel |
| | Informations administratives et financières |
| | Gestion des logiciels et licences |

## 3. Les interfaces GLPI

GLPI propose **deux interfaces** principales.

| Interface | Pour qui | Usage |
|---|---|---|
| **Simplifiée** | Utilisateur final | Créer et suivre ses tickets, réservations, FAQ. Interface **la plus restrictive** |
| **Standard** | Techniciens et administrateurs | Interface **principale** de GLPI : administration, configuration, accès aux modules **selon les droits** de chacun, tâches techniques et administratives |

L'interface standard propose **3 vues de travail** :

| Vue | Contenu |
|---|---|
| **Personnelle** | Travail individuel |
| **Groupe** | Travail du groupe |
| **Globale** | Vue générale |

## 4. Les recherches dans GLPI

Il existe plusieurs méthodes pour retrouver des informations dans le parc informatique.

### A. Recherche rapide

- Recherche **uniquement sur les champs affichés**.
- Peut aussi chercher dans les champs affichés par défaut de **tous les éléments d'inventaire**.

Caractères spéciaux utilisables :

| Caractère | Rôle |
|---|---|
| `^` | Début d'un champ |
| `$` | Fin d'un champ |
| `NULL` | Rechercher les champs vides |
| `^$` | Rechercher une valeur exacte |

Exemple : rechercher un nom commençant par PC avec `^PC`.

### B. Recherche basique multicritères

Permet de **combiner plusieurs critères** pour affiner les résultats.

| Opérateur logique | Signification |
|---|---|
| **ET** | Les deux conditions doivent être respectées |
| **OU** | Au moins une condition doit être respectée |
| **ET PAS** | La première condition est vraie, la seconde est fausse |
| **OU PAS** | La première condition ou la négation de la seconde |

Critères possibles : **contient**, **est**, **n'est pas**, **sous**, **pas sous**, **avant**, **après**.

Elle s'applique à de nombreux paramètres de l'objet concerné et permet aussi des **critères globaux**.

### C. Recherche avancée

Permet d'utiliser des **caractères spéciaux** pour affiner davantage les recherches.

| Syntaxe | Rôle |
|---|---|
| `NULL` | Vérifier qu'un champ est vide |
| `<Nb` / `>Nb` | Comparaison de dates avec un nombre de mois |
| `^` | Tester le début d'un champ |
| `$` | Tester la fin d'un champ |
| `^$` | Tester une valeur exacte |
| `[Année]-[Mois]-[Jour]` | Tester un champ date |

Exemples : `^PC` commence par PC · `PC$` se termine par PC · `^PC$` correspond exactement à PC.

### D. Recherche sauvegardée

Permet de **conserver une recherche** pour la réutiliser plus tard.

| Paramètre | Rôle |
|---|---|
| Nom | Identifier la recherche |
| Visibilité / portée | Définir qui peut y accéder |
| Entité de rattachement | Définir l'entité concernée |
| Récursivité | Inclure ou non les sous-entités |
| Comptage | Afficher un comptage des résultats |

Il est ensuite possible d'accéder à ses recherches sauvegardées.

## 5. Gestion du parc informatique

### A. Menu Parc

Permet de **consulter et gérer** les éléments de l'inventaire.

- Affichage par défaut des ordinateurs
- Personnalisation des colonnes affichées
- Menu de recherche avancée
- Export des données sous différents formats
- Choix du nombre d'éléments affichés par page
- Navigation entre les pages
- Affichage possible de la corbeille

### B. Modification massive

!!! tip "À retenir"
    Permet d'effectuer une **modification sur un ensemble d'éléments en une seule opération**.

Fonctionnement :

1. Effectuer une recherche avancée.
2. Obtenir une liste d'éléments correspondants.
3. Sélectionner les éléments concernés.
4. Appliquer une action à plusieurs éléments.

Elle est généralement utilisée avec les **recherches avancées** et peut s'appliquer à tous les éléments retournés par une recherche.

### C. Fiche élément

Accessible en **cliquant sur un élément** de l'inventaire. Elle contient toutes les informations relatives à cet élément.

- Menu de navigation vertical à gauche
- Certains onglets communs à tous les éléments
- Possibilité d'afficher tous les onglets sur une seule page
- Navigation possible entre les fiches des éléments de la page courante

## 6. Tableau récapitulatif

| Élément | Rôle |
|---|---|
| Inventaire | Recenser le matériel |
| Interface simplifiée | Accès utilisateur |
| Interface standard | Administration et techniciens |
| Recherche rapide | Recherche simple |
| Recherche multicritères | Combiner plusieurs conditions |
| Recherche avancée | Affiner les recherches |
| Recherche sauvegardée | Conserver une recherche |
| Menu Parc | Gérer les équipements |
| Modification massive | Modifier plusieurs éléments |
| Fiche élément | Consulter les détails d'un équipement |

## Exercices

**Exercice 1** : que signifient GLPI et ITSM ? Sous quelle licence est GLPI ?

??? success "Correction"
    GLPI : Gestionnaire Libre de Parc Informatique · ITSM : Information Technology Service Management (gestion des services informatiques) · licence **GPL**.

**Exercice 2** : cite les 4 fonctionnalités principales de gestion de parc.

??? success "Correction"
    Inventaire matériel, composants internes, cartographie réseau, cycle de vie.

**Exercice 3** : interface simplifiée ou standard ? (a) un utilisateur veut suivre son ticket, (b) un technicien configure un module, (c) l'interface la plus restrictive.

??? success "Correction"
    (a) simplifiée · (b) standard · (c) simplifiée.

**Exercice 4** : cite les 3 vues de travail de l'interface standard.

??? success "Correction"
    Personnelle (travail individuel), groupe (travail du groupe), globale (vue générale).

**Exercice 5** : quelle syntaxe pour trouver (a) les noms qui commencent par SRV, (b) ceux qui finissent par 01, (c) exactement PC-ACCUEIL, (d) les champs vides ?

??? success "Correction"
    (a) `^SRV` · (b) `01$` · (c) `^PC-ACCUEIL$` · (d) `NULL`.

**Exercice 6** : tu veux les ordinateurs du site Nantes mais pas ceux sous Windows 10. Quel opérateur logique ?

??? success "Correction"
    **ET PAS** : la première condition est vraie (site Nantes), la seconde est fausse (Windows 10).

**Exercice 7** : cite 4 paramètres d'une recherche sauvegardée.

??? success "Correction"
    Nom, visibilité / portée, entité de rattachement, récursivité, comptage.

**Exercice 8** : remets dans l'ordre les étapes d'une modification massive : sélectionner les éléments, appliquer une action, effectuer une recherche avancée, obtenir une liste.

??? success "Correction"
    1. Effectuer une recherche avancée · 2. Obtenir une liste · 3. Sélectionner les éléments · 4. Appliquer une action.

**Exercice 9** : comment ouvre-t-on la fiche d'un élément ? Cite 2 de ses caractéristiques.

??? success "Correction"
    En cliquant sur un élément de l'inventaire. Menu vertical à gauche, onglets communs, tous les onglets sur une page, navigation entre les fiches de la page courante.
