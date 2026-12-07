---
tags:
  - Sensibilisation ITIL et Gestion de parc
---

# Module 4 – La transition des services

!!! abstract "En bref"
    - **Objectif** : mettre en production les services nouveaux ou améliorés.
    - Tout commence par la **gestion des changements** avec une **RFC** (*Request For Change*).
    - **7 R** : Raised, Reason, Return, Risks, Resources, Responsible, Relationship.
    - **Priorité = impact × urgence** · 3 types : **standard** (pré-approuvé), **normal** (CAB), **urgent** (ECAB).
    - **CI** → **CMDB** → **CMS** (+ **DML** pour les logiciels) · bilan après mise en production : **PIR**.
    - Une bonne base de connaissance (**SKMS**) n'est pas une base qui contient beaucoup de choses, c'est une base **utilisée**.

## 1. La transition des services

**Objectif :** mettre en production les services nouveaux ou améliorés.

Ses rôles :

- Mettre en production en respectant la conception et les coûts.
- Prévoir et gérer les ressources.
- Produire la documentation.
- Surveiller et améliorer les services.
- Respecter la qualité, la sécurité et les délais.
- Améliorer la perception client.

### Les processus de la transition

| Processus | Rôle |
|---|---|
| Gestion des changements | Traiter les demandes de changement (RFC) |
| Gestion des actifs et des configurations | Identifier, contrôler et enregistrer les CI |
| Planification et support à la transition | Organiser les changements et gérer les ressources |
| Évaluation des changements | Mesurer l'impact et les risques, créer la PIR |
| Validation et tests | Garantir le bon fonctionnement, rédiger les PV de recette |
| Déploiements et mise en production | Planifier et déployer les services |
| Gestion de la connaissance | Fournir une information fiable |

!!! tip "À retenir"
    - Tout commence par la **gestion des changements** avec une **RFC**.
    - L'**évaluation des changements** est **indépendante** de la gestion des changements.

## 2. La gestion des changements

**Changement :** ajout, modification ou retrait d'un ou plusieurs CI ou services du SI.

Ses objectifs :

- Avoir des procédures efficaces, voire efficientes.
- Enregistrer les modifications des CI dans le **CMS**.
- Répondre aux clients en minimisant les risques d'interruption.

**Origines d'un changement :** correctifs (incident, problème), législation, organisation, standards, évolution ou création de service, sourcing, innovation.

## 3. Les 7 R

| R | Question |
|---|---|
| **Raised** | Qui a fait la demande ? |
| **Reason** | Pour quelle raison ? |
| **Return** | Quel retour attendu ? |
| **Risks** | Quels risques ? |
| **Resources** | Quelles ressources ? |
| **Responsible** | Qui est responsable ? |
| **Relationship** | Quelles relations avec les autres changements ? |

## 4. La RFC (Request For Change)

**RFC :** formalisation **obligatoire** d'une demande de modification d'un ou plusieurs CI.
Tout client peut en émettre une, mais elle n'est **pas forcément acceptée**.

Contenu d'une RFC :

- Identifiant unique
- Date de la demande et nom du demandeur
- Priorité proposée
- Description du changement
- Risques pendant l'implémentation
- Dates de mise en place
- Ressources nécessaires

**Priorité = impact × urgence**

| Code | Description | GLPI | Priorité de changement |
|---|---|---|---|
| 1 | Critique | Très haute | Urgent / critique |
| 2 | Élevée | Haute | Urgent |
| 3 | Moyen | Moyenne | Normal |
| 4 | Faible | Basse | Normal |
| 5 | Très faible | Très basse | Standard / planifié |

## 5. Les types de changements

| Type | Description | Validation |
|---|---|---|
| **Standard** | Connu, documenté, testé, risque faible, inscrit dans un mini-catalogue | **Pré-approuvé** |
| **Normal** | Évaluation complète avant réalisation | **CAB** |
| **Urgent** | Exceptionnel, court-circuite les procédures | **ECAB** |

### Cycle de vie d'un changement

```
RFC → filtrage, classification, priorisation → préparation → test
    → CAB (accepté, reporté ou abandonné) → mise en production → PIR
    → clôture → mise à jour de la CMDB
```

| Sigle | Nom | Rôle |
|---|---|---|
| **CAB** | Change Advisory Board | Donne un **avis** sur les changements normaux |
| **ECAB** | Emergency Change Advisory Board | **Autorise** les changements urgents |
| **PIR** | Post Implementation Review | Analyse les résultats après la mise en production |

!!! tip "Différence importante"
    - **CAB** = **avis** sur les changements normaux.
    - **ECAB** = **autorisation** en urgence.

## 6. La gestion des actifs et des configurations

**Objectif :** identifier, contrôler, enregistrer, auditer et protéger les CI (les *baselines*).

**CI** (*Configuration Item*) : composant du SI qui contribue à fournir un ou plusieurs services.

- Il est identifié par un **type** et des **attributs**.
- Il peut avoir des **relations** avec d'autres CI : de situation, physiques ou fonctionnelles.
- Exemples : matériel, logiciel, réseau, téléphonie, contrats, documentation, procédures.

### Les outils

| Sigle | Nom | Rôle |
|---|---|---|
| **CMDB** | Configuration Management Data Base | Base qui contient les enregistrements des CI |
| **CMS** | Configuration Management System | Regroupe plusieurs CMDB en une CMDB fédérée |
| **DML** | Definitive Media Library | Coffre des CI logiciels : médias, docs et clés de licence |

```
CI  →  CMDB  →  CMS
(un composant : serveur, logiciel, contrat…)
```

### Les 4 activités de gestion des CI

| Activité | Rôle |
|---|---|
| Identification | Définir les CI, leur granularité, étiqueter le matériel |
| Contrôle | N'enregistrer que les CI autorisés et documentés |
| Gestion des états | Produire des rapports sur l'état des CI |
| Vérifications et audits | Vérifier que les données sont à jour et disponibles |

### Planification

| Type | Contenu |
|---|---|
| Initiale | Périmètre, analyse de l'existant, modélisation de la CMDB, chargement, rôles, formation |
| Itérative | Rechargement des CMDB, ajustement des procédures et des rôles |

## 7. Les mises en production et déploiements

**Objectif :** valider, organiser et planifier les déploiements de façon « industrielle » dans le respect des SLA.

Ses rôles :

- Fournir la documentation d'exploitation.
- Informer et former les utilisateurs.
- Gérer les versions, le nommage, le RACI et les délais.

## 8. La gestion de la connaissance

**Objectif :** donner une information fiable, compréhensible et adaptée à chacun pour prendre les bonnes décisions.

**SKMS** (*Service Knowledge Management System*) : système de gestion de la connaissance.

Ses rôles :

- Enregistrer les situations déjà connues.
- Définir l'architecture, les outils et les procédures.
- Évaluer et améliorer les bases.
- Vérifier que la base est utilisée et savoir qui partage la connaissance.
- Promouvoir les bases et former les utilisateurs.

!!! tip "À retenir"
    Une bonne base n'est pas une base qui contient beaucoup de choses, c'est une base **utilisée**.

## Exercices

**Exercice 1** : quel est l'objectif de la transition des services ? Par quoi tout commence-t-il ?

??? success "Correction"
    Mettre en production les services nouveaux ou améliorés · tout commence par la **gestion des changements** avec une **RFC**.

**Exercice 2** : cite 5 processus de la transition des services avec leur rôle.

??? success "Correction"
    Parmi : gestion des changements (RFC), gestion des actifs et configurations (CI), planification et support (organiser, ressources), évaluation des changements (impact, risques, PIR), validation et tests (PV de recette), déploiements et mise en production, gestion de la connaissance (information fiable).

**Exercice 3** : qu'est-ce qu'un changement ? Donne 4 origines possibles.

??? success "Correction"
    Ajout, modification ou retrait d'un ou plusieurs CI ou services du SI.
    Origines : correctifs (incident, problème), législation, organisation, standards, évolution ou création de service, sourcing, innovation.

**Exercice 4** : donne les 7 R et la question associée à chacun.

??? success "Correction"
    Raised (qui ?), Reason (pourquoi ?), Return (quel retour ?), Risks (quels risques ?), Resources (quelles ressources ?), Responsible (qui est responsable ?), Relationship (quelles relations avec les autres changements ?).

**Exercice 5** : cite 5 éléments que doit contenir une RFC. Une RFC est-elle toujours acceptée ?

??? success "Correction"
    Identifiant unique, date et demandeur, priorité proposée, description, risques, dates de mise en place, ressources. Non : tout client peut en émettre une, mais elle n'est pas forcément acceptée.

**Exercice 6** : comment calcule-t-on la priorité ? Une demande de code 2 (élevée) correspond à quelle priorité dans GLPI et quelle priorité de changement ?

??? success "Correction"
    Priorité = impact × urgence · code 2 → GLPI **Haute** → changement **Urgent**.

**Exercice 7** : standard, normal ou urgent ? (a) installer une imprimante selon une procédure connue, (b) migrer la messagerie vers un nouveau serveur, (c) corriger une faille de sécurité exploitée en ce moment.

??? success "Correction"
    (a) **standard** (pré-approuvé) · (b) **normal** (CAB) · (c) **urgent** (ECAB).

**Exercice 8** : remets le cycle de vie dans l'ordre : PIR, CAB, RFC, mise en production, test, clôture, filtrage/classification, mise à jour de la CMDB, préparation.

??? success "Correction"
    RFC → filtrage/classification/priorisation → préparation → test → CAB → mise en production → PIR → clôture → mise à jour de la CMDB.

**Exercice 9** : quelle est la différence entre le CAB et l'ECAB ? Que fait la PIR ?

??? success "Correction"
    CAB = **avis** sur les changements normaux · ECAB = **autorisation** des changements urgents · PIR = analyse des résultats après la mise en production.

**Exercice 10** : qu'est-ce qu'un CI ? Donne 4 exemples. Quelles relations peut-il avoir ?

??? success "Correction"
    Composant du SI qui contribue à fournir un ou plusieurs services, identifié par un type et des attributs.
    Exemples : matériel, logiciel, réseau, téléphonie, contrats, documentation, procédures. Relations de situation, physiques ou fonctionnelles.

**Exercice 11** : explique CMDB, CMS et DML.

??? success "Correction"
    CMDB = base des enregistrements des CI · CMS = regroupe plusieurs CMDB en une CMDB fédérée · DML = coffre des CI logiciels (médias, docs, clés de licence).

**Exercice 12** : cite les 4 activités de gestion des CI.

??? success "Correction"
    Identification, contrôle, gestion des états, vérifications et audits.

**Exercice 13** : qu'est-ce que le SKMS ? Qu'est-ce qu'une bonne base de connaissance ?

??? success "Correction"
    Système de gestion de la connaissance · une bonne base n'est pas celle qui contient beaucoup de choses, c'est celle qui est **utilisée**.

**Exercice TP – Transition** : pour le service « accueil d'un nouveau commercial », indique pour chaque étape qui intervient et combien de temps ça prend (estimation).

??? success "Correction"
    Exemple de répartition :

    | Étape | Qui | Temps |
    |---|---|---|
    | Vérifier la disponibilité du matériel / bon de commande | Technicien parc | 15 min / 10 min |
    | Sortie du stock, étiquettes, mise à jour du CMS | Technicien parc | 15 min + 5 min par matériel |
    | Vérifier et installer bureau et fauteuil | Technicien parc | 10 à 30 min |
    | Vérifier les prises électriques et réseau | Technicien parc | 15 à 40 min |
    | Installer de nouvelles prises | Entreprise externe | ~10 jours |
    | Paramétrer les ports du switch | Technicien parc | 10 à 20 min |
    | Comptes Active Directory et Microsoft 365 | Administrateur AD | 10 min chacun |

    À retenir : anticiper les délais longs (prises installées par un prestataire externe) avant l'arrivée du salarié.
