---
tags:
  - GLPI
---

# Module 2 – Authentification AD – Habilitations

!!! abstract "En bref"
    - **Entité** : segmente les domaines d'administration (une entité par client), cloisonnement étanche sauf **récursivité**.
    - **Profil** : type d'interface + droits. **Habilitation** = **profil** + **entité**.
    - **Lieux** ≠ **entités** : les lieux placent géographiquement le matériel et les utilisateurs.
    - Base de comptes **interne** (BDD) ou **externe** (LDAP, AD, X509, messagerie) via un **serveur d'authentification**.
    - **Habilitations dynamiques** : attribuées automatiquement par des **règles** lues à chaque connexion.

## 1. Les entités

Notion clé de GLPI. Les entités permettent de **segmenter les domaines d'administration**.

- Gestion **hiérarchique**.
- Cloisonnement **étanche**, sauf avec la **récursivité**.
- En général, **une entité par client**.

## 2. La récursivité

La récursivité rend un objet **visible dans les sous-entités**. Il existe donc des objets **globaux** et des objets **locaux**.

| Exemple | Où le créer |
|---|---|
| Fournisseur **global** | Dans l'entité **la plus haute**, **avec** récursivité |
| Fournisseur **local** | Dans son entité, **sans** récursivité |

## 3. Interface simplifiée / standard

L'interface **standard** est l'interface principale du **technicien**.

- Les modules affichés dépendent du **profil**.
- 3 vues : **personnelle**, **groupe** et **globale**.

L'interface **simplifiée** est celle du profil Self-Service (voir plus bas).

## 4. Les profils

Un profil définit le **type d'interface** et les **droits**.

- Il est propre à une **entité** (récursivité possible).
- Un utilisateur peut avoir **plusieurs profils**.

| Profil prédéfini | Droits |
|---|---|
| **Super-Admin** | Tous les droits |
| **Admin** | Tous les droits d'administration |
| **Technicien** | Lecture de l'inventaire + gestion des tickets |
| **Hotliner** | Saisie et suivi de ticket, mais ne peut pas en être attribué |
| **Observer** | Lecture de l'inventaire et de la gestion |
| **Self-Service** | Profil **par défaut**, interface **simplifiée** : créer et suivre ses tickets, réservations, FAQ |

## 5. Création de profils

Les droits se règlent par domaine :

| Domaine | Contenu |
|---|---|
| **Parc** | Inventaire |
| **Assistance** | Tickets |
| **Cycle de vie** | Suivi des tickets |
| **Gestion** | Licences, fournisseurs, budgets… |
| **Outils** | Rapports, base de connaissances, projets, tâches… |
| **Administration** | Règles d'automatisation, entités, groupes… |
| **Configuration** | Configuration globale, lieux, intitulés, calendriers… |

Droits possibles sur chaque élément : **Lecture**, **Mettre à jour**, **Créer**, **Supprimer**, **Purger**, **Lire les notes**, **Mise à jour des notes**, **Sélectionner / désélectionner tout**.

## 6. Les intitulés

Deux formats :

| Format | Principe |
|---|---|
| Liste **à plat** | Liste simple (format par défaut) |
| Liste **arborescente** | Liste avec une **hiérarchie** |

Beaucoup de listes sont paramétrables : lieux, statuts de matériels, fournisseurs, constructeurs, catégories de tickets, prises réseau, calendriers, noms de logiciels…

## 7. Les lieux

Les lieux servent à **placer géographiquement** les éléments d'inventaire et les utilisateurs.

- Liste **arborescente**.
- **Convention de nommage obligatoire**.

!!! danger "Attention"
    Ne pas confondre les **lieux** et les **entités**.

## 8. Les utilisateurs : base de comptes

| Base | Fonctionnement |
|---|---|
| **Interne** | Comptes stockés dans la **base de données** de GLPI |
| **Externe** | **Authentification dynamique et centralisée** : LDAP, LDAP Active Directory, certificats X509, messagerie (comptes POP/IMAP). Nécessite l'ajout d'un **serveur d'authentification** |

Avec une base externe :

- **import manuel** possible en amont ;
- **import automatique** à la **première connexion** ;
- les champs de l'utilisateur sont alimentés depuis les **attributs AD**.

## 9. Serveur d'authentification AD

Chemin : **Configuration → Authentification → Annuaires LDAP → +**

- **Préconfiguration Active Directory** disponible.
- **Filtre automatique** qui exclut les utilisateurs **désactivés**.

Configuration obligatoire :

| Champ | Exemple / remarque |
|---|---|
| **Nom** | Nom du serveur dans GLPI |
| **Serveur** | Adresse IP du serveur AD |
| **Base DN** | `DC=mondomaine,DC=monTLD` |
| **DN du compte** | Compte **admin du domaine** au minimum, format `CN=Admin,OU=admins,OU=…` |
| **Mot de passe du compte** | Mot de passe de ce compte |

## 10. Les habilitations

Une habilitation définit les **droits** et la **portée** d'un utilisateur.

**Habilitation = profil (droits) + entité (portée)**

- **Récursivité** possible sur les entités enfants.
- **Plusieurs habilitations** par utilisateur.
- Gestion **statique** ou **dynamique** (via des règles).

## 11. Les habilitations dynamiques

Attribution **automatique** grâce à des **règles d'affectation d'habilitations** à un utilisateur.

- Toutes les règles sont **lues à chaque connexion**.
- L'**ordre de création** n'a pas d'importance.
- **Une règle par habilitation**.
- Critères : **globaux / internes à GLPI** ou **LDAP**.
- Actions : **profil**, **entité**, **récursivité**, **refus d'import**…

## 12. Mise en œuvre

| Étape | Exemple |
|---|---|
| 1. **Identification des droits** | Technicien sur l'entité du client pour le profil Technicien |
| 2. **Création des groupes AD** | Groupe global `GG_GLPI_technicien` |
| 3. **Création des utilisateurs AD** et assignation | Les utilisateurs de `GG_Technicien` sont placés dans le groupe `GG_GLPI_technicien` |
| 4. **Règles d'affectation** | Critère : membre de `GG_GLPI_technicien` → action : profil Technicien, entité du client |
| 5. **Vérification** | Profil et entité des techniciens après leur import dans GLPI |

## Exercices

**Exercice 1** : à quoi servent les entités dans GLPI ? Combien en crée-t-on en général ?

??? success "Correction"
    À **segmenter les domaines d'administration**, avec une gestion hiérarchique et un cloisonnement étanche (sauf récursivité). En général, **une entité par client**.

**Exercice 2** : tu veux qu'un fournisseur soit visible par tous les clients. Où le crées-tu et avec quelle option ?

??? success "Correction"
    Dans l'**entité la plus haute**, **avec la récursivité** : c'est un objet global. Sans récursivité, il resterait local à son entité.

**Exercice 3** : quel profil est attribué par défaut et quelle interface utilise-t-il ?

??? success "Correction"
    **Self-Service**, avec l'interface **simplifiée** : créer et suivre ses tickets, réservations, FAQ.

**Exercice 4** : quelle différence entre le profil Technicien et le profil Hotliner ?

??? success "Correction"
    Le **Technicien** lit l'inventaire et gère les tickets. Le **Hotliner** saisit et suit les tickets, mais **ne peut pas en être attribué**.

**Exercice 5** : dans quel domaine de droits règles-tu l'accès aux règles d'automatisation ? Et aux calendriers ?

??? success "Correction"
    Règles d'automatisation : **Administration**. Calendriers : **Configuration**.

**Exercice 6** : quels sont les deux formats d'intitulés ?

??? success "Correction"
    Liste **à plat** (par défaut) et liste **arborescente** (hiérarchie).

**Exercice 7** : un collègue veut créer une entité par bâtiment pour ranger le matériel. Qu'en penses-tu ?

??? success "Correction"
    Il confond **lieux** et **entités**. Pour placer le matériel géographiquement, on utilise les **lieux** (liste arborescente avec convention de nommage). Les entités servent à segmenter l'administration (par client).

**Exercice 8** : cite 3 types de bases de comptes externes. Que faut-il ajouter dans GLPI pour les utiliser ?

??? success "Correction"
    LDAP, LDAP Active Directory, certificats X509, messagerie (POP/IMAP). Il faut ajouter un **serveur d'authentification**.

**Exercice 9** : ajoute un annuaire AD dans GLPI. Donne le chemin et les champs obligatoires pour le domaine `eni.local`.

??? success "Correction"
    **Configuration → Authentification → Annuaires LDAP → +**, préconfiguration **Active Directory**.

    - Nom ;
    - Serveur : IP du serveur AD ;
    - Base DN : `DC=eni,DC=local` ;
    - DN du compte : un compte admin du domaine au minimum (`CN=Admin,OU=admins,…`) ;
    - Mot de passe du compte.

**Exercice 10** : complète : habilitation = … + … .

??? success "Correction"
    Habilitation = **profil** (droits) + **entité** (portée).

**Exercice 11** : vrai ou faux ? Les règles d'affectation d'habilitations sont lues dans l'ordre de création, une seule fois au premier import.

??? success "Correction"
    **Faux.** Toutes les règles sont lues **à chaque connexion** et l'ordre de création n'a pas d'importance.

**Exercice 12** : remets dans l'ordre les étapes de mise en œuvre : règles d'affectation, création des groupes AD, vérification, identification des droits, création des utilisateurs AD.

??? success "Correction"
    1. Identification des droits
    2. Création des groupes AD
    3. Création des utilisateurs AD et assignation aux groupes
    4. Règles d'affectation
    5. Vérification
