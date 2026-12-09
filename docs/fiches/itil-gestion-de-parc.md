---
tags:
  - Fiche mémo
---

# Fiche mémo – Sensibilisation ITIL et Gestion de parc

<div class="fiche-actions" markdown="0"><button class="exo-btn" onclick="window.print()">🖨 Imprimer / PDF</button></div>

!!! info "Fiche générée automatiquement"
    Les « En bref » et les commandes de chaque module de ce cours, rien de plus.

## Module 1 – Présentation d'ITIL et historique

- **ITIL** = *Information Technology Infrastructure Library* : les **bonnes pratiques** pour un SI le plus efficace et efficient possible.
- Normes liées : **ISO 9001** (qualité par les processus), **ISO 20000** (gestion des SI, 13 processus).
- Acteurs : **OGC** (propriétaire), **Axelos** (gère ITIL depuis 2014), organismes de certification, **ITSMF** (association d'utilisateurs).

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m01-presentation-itil.md)

## Module 2 – La gestion des services

- **Service** : moyens qui apportent de la **valeur** au client sans qu'il supporte ni les **coûts** ni les **risques**.
- Valeur = **utilité** (le service est utile) **+** **garantie** (le service est utilisable).
- **5 acteurs** : fournisseur (types 1, 2, 3), client, utilisateur, propriétaire de service, gestionnaire de service.
- **Processus** = suite d'activités vers un objectif · **fonction** = groupe de personnes avec ses outils (4 fonctions).
- **Efficacité** (objectifs atteints ?) · **efficience** (ressources bien utilisées ?) · rôles avec le modèle **RACI**.
- **Cycle de vie** : stratégie → conception → transition → exploitation, avec l'amélioration continue.

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m02-gestion-services.md)

## Module 3 – Les publications centrales : stratégie et conception des services

- **Stratégie** : 5 processus (stratégie, portefeuille, demandes, financière, relation métier) · **4 P** : Perspective, Position, Plan, Pattern.
- **Portefeuille** = tous les services · **Catalogue** = services actuellement proposés aux clients.
- Finances : **ROI**, **TCO**, coûts directs / indirects / cachés, **prix = coût + marge**.
- **Conception** : concevoir des services conformes à la stratégie et aux besoins (SLR → SLA) · **4 P** : Personnes, Processus, Produits, Partenaires.
- Contrats : **SLA** (fournisseur ↔ client), **OLA** (interne), **UC** (prestataire externe).
- Disponibilité = **fiabilité** + **maintenabilité** · **PCA** = continuer l'activité, **PRA** = remettre l'informatique en marche.
- Sécurité : **disponibilité, confidentialité, intégrité, authenticité, non-répudiation**.

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m03-strategie-conception.md)

## Module 4 – La transition des services

- **Objectif** : mettre en production les services nouveaux ou améliorés.
- Tout commence par la **gestion des changements** avec une **RFC** (*Request For Change*).
- **7 R** : Raised, Reason, Return, Risks, Resources, Responsible, Relationship.
- **Priorité = impact × urgence** · 3 types : **standard** (pré-approuvé), **normal** (CAB), **urgent** (ECAB).
- **CI** → **CMDB** → **CMS** (+ **DML** pour les logiciels) · bilan après mise en production : **PIR**.
- Une bonne base de connaissance (**SKMS**) n'est pas une base qui contient beaucoup de choses, c'est une base **utilisée**.

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m04-transition-services.md)

## Module 5 – Découverte de GLPI

- **GLPI** = *Gestionnaire Libre de Parc Informatique* : logiciel libre (licence **GPL**) pour gérer un **parc informatique** et un **centre de services**.
- **ITSM** = *Information Technology Service Management* : GLPI est conforme aux pratiques ITIL.
- 2 interfaces : **simplifiée** (utilisateurs finaux) et **standard** (techniciens et administrateurs).
- 4 recherches : **rapide**, **multicritères**, **avancée** (`^`, `$`, `NULL`…), **sauvegardée**.
- Menu **Parc**, **modification massive**, **fiche élément**.

| Commande | Rôle |
|---|---|
| `^` | Début d'un champ |
| `$` | Fin d'un champ |
| `NULL` | Rechercher les champs vides |
| `^$` | Rechercher une valeur exacte |
| `NULL` | Vérifier qu'un champ est vide |
| `Nb` | Comparaison de dates avec un nombre de mois |
| `^` | Tester le début d'un champ |
| `$` | Tester la fin d'un champ |
| `^$` | Tester une valeur exacte |
| `[Année]-[Mois]-[Jour]` | Tester un champ date |

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m05-glpi.md)

## Module 6 – Les publications centrales : exploitation des services

- **Objectif** : assurer le bon fonctionnement quotidien du SI en respectant les niveaux de service convenus.
- **4 fonctions ITIL v3** : centre de services, gestion technique, gestion des opérations, gestion des applications.
- **Centre de services** (Service Desk) : point de contact unique entre les utilisateurs et la DSI.
- Notions : **événement**, **incident**, **problème**, **erreur connue**.
- Processus : exécution des requêtes, gestion des accès, des incidents (**priorité = impact × urgence**), des problèmes (**KEDB**), des événements (4 types).

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m06-exploitation-services.md)

## Module 7 – Les publications centrales : amélioration continue des services

- **CSI** = *Continual Service Improvement* : améliorer en permanence la qualité des services et leur rentabilité.
- Indicateurs : **KPI** (mesurer les résultats), **CSF** (facteur clé de succès), **baseline** (état de référence).
- 3 types de métriques : **technique**, **processus**, **service**.
- **Roue de Deming (PDCA)** : Plan → Do → Check → Act, en boucle.

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m07-amelioration-continue.md)

## Module 8 – Savoirs, savoir-faire et savoir-être

- **Technicien support** : résoudre les incidents et problèmes des utilisateurs en assurant le bon fonctionnement du SI.
- 3 types de compétences : **savoir** (connaissances), **savoir-faire** (compétences), **savoir-être** (aptitudes).
- Savoir : veille technologique + **base de connaissances** (wiki, intranet, GLPI…).
- Savoir-faire : **communication** externe / interne, verbale / non verbale.
- Savoir-être : sang-froid, disponibilité, écoute, facilité de parole, adaptation.

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m08-savoirs.md)

## Module 9 – Assistance avec GLPI

- **GLPI** : outil de gestion de parc et de tickets conforme aux bonnes pratiques ITIL.
- Un **ticket** permet de solliciter la DSI pour un **incident** ou une **demande**.
- 3 canaux de création : **GLPI**, **mail**, **téléphone**.
- Cycle de vie : nouveau → en cours (attribué) → en cours (planifié) ou en attente → résolu → clos.

[:octicons-arrow-right-24: Voir le module](../cours/itil-gestion-de-parc/m09-assistance-glpi.md)
