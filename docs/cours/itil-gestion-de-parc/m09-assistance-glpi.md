---
tags:
  - Sensibilisation ITIL et Gestion de parc
---

# Module 9 – Assistance avec GLPI

!!! abstract "En bref"
    - **GLPI** : outil de gestion de parc et de tickets conforme aux bonnes pratiques ITIL.
    - Un **ticket** permet de solliciter la DSI pour un **incident** ou une **demande**.
    - 3 canaux de création : **GLPI**, **mail**, **téléphone**.
    - Cycle de vie : nouveau → en cours (attribué) → en cours (planifié) ou en attente → résolu → clos.

## 1. GLPI et la gestion des tickets

**GLPI** (*Gestionnaire Libre de Parc Informatique*) : outil de **gestion de parc** et de **tickets** conforme aux bonnes pratiques **ITIL**.

Un **ticket** permet de solliciter la **DSI** pour un **incident** ou une **demande**.

**Avantages :** traçabilité, détection de problèmes, répartition des tâches, communication, centralisation et statistiques.

## 2. La création d'un ticket

| Canal | Fonctionnement |
|---|---|
| **GLPI** | Interface anonyme, simplifiée ou standard |
| **Mail** | Envoi à une boîte mail support avec configuration d'un **collecteur** |
| **Téléphone** | Création du ticket par le technicien depuis l'interface standard |

## 3. Le cycle de vie d'un ticket

```mermaid
flowchart TB
    A(["Nouveau"]) --> B(["En cours (attribué)"])
    B --> C(["En cours (planifié)"])
    B --> D(["En attente"])
    C --> E(["Résolu"])
    D --> E
    E --> F(["Clos"])
```

## Exercices

**Exercice 1** : à quoi sert un ticket ? Cite 3 avantages de la gestion par tickets.

??? success "Correction"
    Solliciter la DSI pour un incident ou une demande. Avantages : traçabilité, détection de problèmes, répartition des tâches, communication, centralisation, statistiques.

**Exercice 2** : par quel canal ? (a) l'utilisateur appelle le support, (b) l'utilisateur écrit à support@entreprise.fr, (c) l'utilisateur remplit le formulaire de l'interface simplifiée.

??? success "Correction"
    (a) téléphone : le technicien crée le ticket depuis l'interface standard · (b) mail : boîte support + collecteur · (c) GLPI.

**Exercice 3** : que faut-il configurer dans GLPI pour que les mails deviennent des tickets ?

??? success "Correction"
    Un **collecteur** relié à la boîte mail support.

**Exercice 4** : donne le cycle de vie d'un ticket.

??? success "Correction"
    Nouveau → en cours (attribué) → en cours (planifié) ou en attente → résolu → clos.

**Exercice 5** : un technicien attend une pièce commandée pour réparer un PC. Dans quel statut met-il le ticket ?

??? success "Correction"
    **En attente**.
