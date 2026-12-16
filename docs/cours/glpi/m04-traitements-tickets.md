---
tags:
  - GLPI
---

# Module 4 – Assistance – Traitements automatisés des tickets

!!! abstract "En bref"
    - **Ticket** : solliciter le centre de services et suivre les interventions (incident ou demande).
    - Création : interface anonyme, simplifiée, standard, mail ou téléphone.
    - **Gabarit de ticket** : personnalise le formulaire (champs obligatoires, masqués, prédéfinis).
    - **Règles métier** : configurent automatiquement les tickets (critères → actions).
    - **SLA** (TTO, TTR) et **niveaux d'escalade**. Ordre : catégories → gabarits → SLA → escalade → règles.

## 1. Le ticket

**Objectif :** solliciter le **centre de services** et assurer le **suivi des interventions**.

| Type | Définition |
|---|---|
| **Incident** | Dysfonctionnement d'un service |
| **Demande** | Besoin exprimé par un utilisateur |

Le ticket possède un **cycle de vie** composé de plusieurs **statuts**. Il permet la **traçabilité**, la **détection de problèmes**, la **répartition des tâches** et la **communication**.

## 2. Création d'un ticket

| Canal | Principe |
|---|---|
| **Interface anonyme** | Sans authentification, entité racine par défaut |
| **Interface simplifiée** | Utilisateur authentifié, formulaire personnalisé |
| **Interface standard** | Support N1/N2, accès à plus de champs |
| **Mail** | Boîte mail support + **collecteur** |
| **Téléphone** | Saisie par un technicien |

- Interface anonyme : `http(s)://<@glpi>/front/helpdesk.html`
- Interface standard : **Assistance → Tickets → +**

L'interface simplifiée permet également d'**associer des CI**, des **documents** et d'effectuer un **suivi par mail**.

## 3. Les gabarits de ticket

**Gabarit** : modèle permettant de **personnaliser le formulaire de saisie** d'un ticket.

| Champs | Rôle |
|---|---|
| **Obligatoires** | Doivent être renseignés |
| **Masqués** | Invisibles pour l'utilisateur |
| **Prédéfinis** | Automatiquement renseignés |

### Fonctionnement

```mermaid
flowchart TB
    A(["Gabarit par défaut"]) --> B(["Choix de la catégorie<br/>Exemple : Bureautique"])
    B --> C(["Incident"])
    B --> D(["Demande"])
    C --> E(["Gabarit 1"])
    D --> F(["Gabarit 2"])
    classDef violet fill:#b388ff22,stroke:#b388ff,stroke-width:2px
    class A,B,C,D,E,F violet
```

### Création et bonnes pratiques

Chemin : **Assistance → Tickets → Gabarits**

- Créer les **catégories avant** les gabarits.
- Nommage : **catégorie-type**.
- Jusqu'à **deux gabarits par catégorie**.
- Attention à l'**entité active** et à la **récursivité**.

!!! danger "À retenir"
    Privilégier les **gabarits** pour le **visuel** et les **règles métier** pour le **paramétrage** du ticket.

## 4. Les règles métier

Chemin : **Administration → Règles**

Les règles métier permettent de **configurer automatiquement** les tickets.

| Critères (conditions) | Actions |
|---|---|
| Type | Attribuer une priorité |
| Catégorie | Attribuer un technicien |
| Autres champs | Attribuer un groupe ou un SLA |

Dans le fonctionnement présenté par le cours, les règles sont **lues à la création du ticket**, toutes sont **interprétées** et leur **ordre est important**.

```mermaid
flowchart TB
    A(["Saisie du ticket (gabarit)"]) --> B(["Envoi du ticket"])
    B --> C(["Règles métier<br/>Critères → Actions"])
    C --> D(["Modification du ticket"])
    D --> E(["Base de données"])
    classDef bleu fill:transparent,stroke:#b388ff,stroke-width:2px
    classDef rouge fill:#ef535033,stroke:#ef5350,stroke-width:2px
    class A,B,D,E bleu
    class C rouge
```

## 5. Les niveaux de services (SLA)

**SLA** (*Service Level Agreement*) : accord de niveau de service.

Chemin : **Configuration → Niveaux de services**

| Sigle | Signification | Rôle |
|---|---|---|
| **TTO** | *Time To Own* | Délai max de **prise en charge** |
| **TTR** | *Time To Resolve* | Délai max de **résolution** |

- Le SLA est attribué **manuellement** ou **automatiquement** par une règle métier.
- Le délai est calculé selon le **calendrier de travail**.
- Le dépassement du délai est **informatif**, **non bloquant**.

### Les niveaux d'escalade

Ils permettent de **modifier automatiquement un ticket pendant son cycle de vie**.

```mermaid
flowchart TB
    A(["Déclencheur temporel"]) --> B(["Critères (facultatifs)"])
    B --> C(["Actions automatiques"])
    classDef violet fill:#b388ff22,stroke:#b388ff,stroke-width:2px
    class A,B,C violet
```

Exemple : délai bientôt dépassé → **augmentation de la priorité** ou **transfert au support N2**.

## 6. Ordre de création

1. Catégories de tickets
2. Gabarits + liaison aux catégories
3. SLA
4. Niveaux d'escalade
5. Règles métier

## Exercices

**Exercice 1** : quelle différence entre un incident et une demande ? Donne un exemple de chaque.

??? success "Correction"
    **Incident** : dysfonctionnement d'un service (ex. l'imprimante ne fonctionne plus). **Demande** : besoin exprimé par un utilisateur (ex. installer un logiciel).

**Exercice 2** : cite les 4 apports du ticket.

??? success "Correction"
    Traçabilité, détection de problèmes, répartition des tâches, communication.

**Exercice 3** : un utilisateur sans compte doit pouvoir créer un ticket. Quelle interface et quelle adresse ? Dans quelle entité arrive le ticket ?

??? success "Correction"
    L'**interface anonyme** : `http(s)://<@glpi>/front/helpdesk.html`, sans authentification. Le ticket arrive dans l'**entité racine** par défaut.

**Exercice 4** : un utilisateur appelle le support. Qui crée le ticket et depuis quelle interface ?

??? success "Correction"
    Un **technicien**, depuis l'**interface standard** : Assistance → Tickets → +.

**Exercice 5** : que faut-il configurer pour créer des tickets à partir des mails ?

??? success "Correction"
    Une **boîte mail support** et un **collecteur**.

**Exercice 6** : dans un gabarit, tu veux que l'utilisateur ne voie pas le champ « Priorité » mais qu'il soit rempli tout seul. Quels types de champs utilises-tu ?

??? success "Correction"
    Un champ **masqué** (invisible pour l'utilisateur) et **prédéfini** (automatiquement renseigné).

**Exercice 7** : cite 3 bonnes pratiques de création des gabarits de ticket.

??? success "Correction"
    Créer les catégories avant les gabarits ; nommage catégorie-type ; jusqu'à deux gabarits par catégorie ; attention à l'entité active et à la récursivité.

**Exercice 8** : gabarit ou règle métier ? (a) cacher un champ, (b) attribuer automatiquement un technicien selon la catégorie.

??? success "Correction"
    (a) **Gabarit** (le visuel). (b) **Règle métier** (le paramétrage du ticket).

**Exercice 9** : crée une règle métier : tout ticket de catégorie « Bureautique » est attribué au groupe N1 avec une priorité moyenne. Donne les critères et les actions.

??? success "Correction"
    **Administration → Règles**. Critère : catégorie = Bureautique. Actions : attribuer le groupe N1, attribuer la priorité moyenne.

**Exercice 10** : que signifient TTO et TTR ? Que se passe-t-il si le délai est dépassé ?

??? success "Correction"
    **TTO** (*Time To Own*) : délai max de prise en charge. **TTR** (*Time To Resolve*) : délai max de résolution. Le dépassement est **informatif, non bloquant**.

**Exercice 11** : un ticket ouvert vendredi à 17 h avec un TTR de 4 h : le délai compte-t-il le week-end ?

??? success "Correction"
    Non, le délai est calculé selon le **calendrier de travail**.

**Exercice 12** : propose un niveau d'escalade pour un ticket dont le TTR est bientôt dépassé.

??? success "Correction"
    Déclencheur temporel (délai bientôt dépassé) → critères facultatifs → action automatique : augmenter la priorité ou transférer au support N2.

**Exercice 13** : remets dans l'ordre : règles métier, SLA, catégories de tickets, niveaux d'escalade, gabarits.

??? success "Correction"
    Catégories de tickets → gabarits (+ liaison aux catégories) → SLA → niveaux d'escalade → règles métier.
