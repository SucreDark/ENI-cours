---
tags:
  - Sensibilisation ITIL et Gestion de parc
---

# Module 2 – La gestion des services

!!! abstract "En bref"
    - **Service** : moyens qui apportent de la **valeur** au client sans qu'il supporte ni les **coûts** ni les **risques**.
    - Valeur = **utilité** (le service est utile) **+** **garantie** (le service est utilisable).
    - **5 acteurs** : fournisseur (types 1, 2, 3), client, utilisateur, propriétaire de service, gestionnaire de service.
    - **Processus** = suite d'activités vers un objectif · **fonction** = groupe de personnes avec ses outils (4 fonctions).
    - **Efficacité** (objectifs atteints ?) · **efficience** (ressources bien utilisées ?) · rôles avec le modèle **RACI**.
    - **Cycle de vie** : stratégie → conception → transition → exploitation, avec l'amélioration continue.

## 1. Projet et service

| | Rôle |
|---|---|
| **Projet** | Implémente de nouvelles fonctionnalités (nouveaux besoins, législation, technologie) |
| **Service** | Répond à un besoin client : qualité, alignement sur le client, maîtrise des coûts |

**Service** : ensemble de moyens permettant d'apporter de la **valeur** au client sans qu'il en supporte ni les **coûts** ni les **risques**.

Il comprend : l'application et l'infrastructure, la documentation, la formation, le support et l'assistance aux utilisateurs.

## 2. Création de valeur

| Condition | Contenu |
|---|---|
| **Utilité** | Améliore les performances, supprime des contraintes |
| **Garantie** | Disponibilité, performance, continuité de service, sécurité, heures d'ouverture |

!!! tip "À retenir"
    - Utilité = le service est **utile**.
    - Garantie = le service est **utilisable**.
    - **Valeur = utilité + garantie.**

## 3. Les 5 acteurs

| Acteur | Rôle |
|---|---|
| **Fournisseur** | Met à disposition les services informatiques |
| **Client** | Exprime les besoins, négocie, valide et **paie** |
| **Utilisateur** | Utilise le service au quotidien |
| **Propriétaire de service** | Suit le service, ses évolutions et ses améliorations |
| **Gestionnaire de service** | Coordonne les services et la démarche ITIL |

### Les 3 types de fournisseurs

| Type | Fournisseur |
|---|---|
| **Type 1** | **Interne** à une organisation |
| **Type 2** | Services **partagés** entre plusieurs organisations |
| **Type 3** | **Externe** : propose ses services à différentes entreprises |

## 4. Fonctions et processus

**Processus** : suite d'**activités structurées et logiques** poursuivant un objectif défini.

Caractéristiques : entrées et sorties, résultats attendus et clients, déclencheurs, rôles et responsabilités, **mesurable**, **documenté** et **contrôlé**.

**Fonction** : groupe de personnes disposant d'outils et de ressources spécifiques pour réaliser des travaux.

Les **4 fonctions** ITIL :

1. Centre de services
2. Gestion des opérations
3. Gestion technique
4. Gestion des applications

## 5. Efficacité et efficience

| Mesure | Question | Exemple |
|---|---|---|
| **Efficacité** | Les **objectifs** sont-ils atteints ? | Le problème informatique est résolu |
| **Efficience** | Les **ressources** sont-elles suffisantes et bien utilisées ? | Il est résolu avec le moins de temps et de ressources possible |

## 6. Le modèle RACI

Représente les **rôles et responsabilités** de chacun pour une action.

| Lettre | Signification | Règle |
|---|---|---|
| **R** – Responsible | **Réalise** l'action | Au moins 1 par action |
| **A** – Accountable | **Autorise et assume** la responsabilité | **1 seul** par action |
| **C** – Consulted | Est **consulté** et donne son avis | Au moins 1 par action |
| **I** – Informed | Est **informé** de l'avancement | Au moins 1 par action |

## 7. Cycle de vie des services

```mermaid
flowchart TB
    A(["1. Stratégie des services<br/>idée exprimant un besoin"]) --> B(["2. Conception des services<br/>étude, conception et définition des besoins"])
    B --> C(["3. Transition des services<br/>mise en place et passage en production"])
    C --> D(["4. Exploitation des services<br/>analyse des retours et fonctionnement du service"])
    D -.-> E(["⟳ Amélioration continue"])
    E -.-> A
```

L'amélioration continue accompagne tout le cycle de vie des services.

## 8. Vocabulaire à connaître

| Abréviation | Signification |
|---|---|
| **ITIL** | Information Technology Infrastructure Library |
| **DSI** | Direction des systèmes d'information |
| **SLA** | Service Level Agreement (contrat de niveau de service) |
| **OLA** | Operational Level Agreement (accord de niveau opérationnel) |

## Exercices

**Exercice 1** : quelle différence entre un projet et un service ?

??? success "Correction"
    Projet : implémente de nouvelles fonctionnalités (besoins, législation, technologie) · service : répond à un besoin client (qualité, alignement client, maîtrise des coûts).

**Exercice 2** : définis un service selon ITIL.

??? success "Correction"
    Ensemble de moyens permettant d'apporter de la valeur au client sans qu'il en supporte ni les coûts ni les risques.

**Exercice 3** : quelles sont les 2 conditions pour créer de la valeur ? Que veut dire chacune ?

??? success "Correction"
    **Utilité** = le service est utile (améliore les performances, supprime des contraintes) · **garantie** = le service est utilisable (disponibilité, performance, continuité, sécurité, heures d'ouverture). Valeur = utilité + garantie.

**Exercice 4** : fournisseur de type 1, 2 ou 3 ? (a) un centre de services partagé par plusieurs filiales, (b) un hébergeur qui vend à différentes entreprises, (c) le service informatique interne d'une entreprise.

??? success "Correction"
    (a) **type 2** · (b) **type 3** · (c) **type 1**.

**Exercice 5** : quel acteur ? (a) il paie le service, (b) il utilise le service au quotidien, (c) il coordonne les services et la démarche ITIL, (d) il suit les évolutions d'un service.

??? success "Correction"
    (a) client · (b) utilisateur · (c) gestionnaire de service · (d) propriétaire de service.

**Exercice 6** : cite 4 caractéristiques d'un processus.

??? success "Correction"
    Entrées et sorties, résultats attendus et clients, déclencheurs, rôles et responsabilités, mesurable, documenté et contrôlé.

**Exercice 7** : efficacité ou efficience ? (a) le problème est résolu, (b) il est résolu en 10 minutes par un seul technicien.

??? success "Correction"
    (a) efficacité (objectif atteint) · (b) efficience (peu de temps et de ressources).

**Exercice 8** : cite les 4 fonctions ITIL.

??? success "Correction"
    Centre de services, gestion des opérations, gestion technique, gestion des applications.

**Exercice 9** : que signifient R, A, C, I ? Combien de A par action ?

??? success "Correction"
    Responsible (réalise), Accountable (autorise et assume la responsabilité), Consulted (consulté, donne son avis), Informed (informé de l'avancement) · **un seul A** par action, au moins 1 R, C et I.

**Exercice 10** : donne les étapes du cycle de vie des services.

??? success "Correction"
    Stratégie → conception → transition → exploitation, avec l'amélioration continue qui accompagne tout le cycle.

**Exercice 11** : que signifient DSI, SLA et OLA ?

??? success "Correction"
    DSI : Direction des systèmes d'information · SLA : Service Level Agreement (contrat de niveau de service) · OLA : Operational Level Agreement (accord de niveau opérationnel).
