---
tags:
  - Sensibilisation ITIL et Gestion de parc
---

# Module 3 – Les publications centrales : stratégie et conception des services

!!! abstract "En bref"
    - **Stratégie** : 5 processus (stratégie, portefeuille, demandes, financière, relation métier) · **4 P** : Perspective, Position, Plan, Pattern.
    - **Portefeuille** = tous les services · **Catalogue** = services actuellement proposés aux clients.
    - Finances : **ROI**, **TCO**, coûts directs / indirects / cachés, **prix = coût + marge**.
    - **Conception** : concevoir des services conformes à la stratégie et aux besoins (SLR → SLA) · **4 P** : Personnes, Processus, Produits, Partenaires.
    - Contrats : **SLA** (fournisseur ↔ client), **OLA** (interne), **UC** (prestataire externe).
    - Disponibilité = **fiabilité** + **maintenabilité** · **PCA** = continuer l'activité, **PRA** = remettre l'informatique en marche.
    - Sécurité : **disponibilité, confidentialité, intégrité, authenticité, non-répudiation**.

## 0. La stratégie des services

**Objectif :** définir quels services proposer aux clients et comment apporter de la valeur, tout en restant concurrentiel.

**Ses rôles :**

- Planifier et définir les services proposés.
- Répondre aux besoins des clients.
- Anticiper les évolutions et les conflits possibles.
- Assurer la qualité des services.

## 1. La stratégie des services : les 5 processus

| Processus | Rôle |
|---|---|
| Gestion de la stratégie | Définir la stratégie selon le marché et les capacités de l'entreprise |
| Gestion du portefeuille | Lister les services futurs, actuels et retirés |
| Gestion des demandes | Analyser les besoins actuels et futurs |
| Gestion financière | Analyser les coûts et définir les prix |
| Gestion de la relation métier | Maintenir une relation de confiance avec les clients |

!!! tip "À retenir"
    - **Portefeuille** = **tous** les services.
    - **Catalogue** = services **actuellement proposés** aux clients.

## 2. Les 4 P de la stratégie

| P | Signification | Contenu |
|---|---|---|
| **Perspective** | Vision | Vision et mission de l'entreprise |
| **Position** | Positionnement | Politiques et éléments différenciateurs |
| **Plan** | Planification | Méthodes et exécution |
| **Pattern** | Pérennisation | Décisions et actions cohérentes dans le temps |

## 3. Terminologie financière

| Terme | Définition |
|---|---|
| **ROI** | Retour sur investissement : valeur produite par rapport à la dépense |
| **TCO** | Coût total de possession d'un service |
| Coût direct | Dépense directement liée au service (matériel) |
| Coût indirect | Dépense liée à l'entreprise (locaux) |
| Coût caché | Dépense moins visible (manque de formation) |
| **Prix** | Coût + marge |

## 4. La conception des services

**Objectif :** concevoir des services conformes à la stratégie et aux besoins des clients.

Ses rôles :

- Recueillir les exigences du client (**SLR**).
- Définir la solution technique.
- Identifier les contraintes du SI.
- Définir les processus.
- Définir les indicateurs de mesure.

Les **indicateurs** permettent de vérifier :

- l'évolution des données du service ;
- le respect de ce qui a été vendu au client ;
- le respect des **SLA** ;
- l'efficacité et l'efficience du service.

## 5. Les processus de conception

| Processus | Rôle |
|---|---|
| Coordination de la conception | Coordonner les processus de création |
| Gestion du catalogue | Maintenir les informations des services à jour |
| Gestion des niveaux de service | Définir les besoins et moyens nécessaires (SLA) |
| Gestion de la disponibilité | Respecter les niveaux de disponibilité |
| Gestion de la capacité | Fournir les services au meilleur coût |
| Gestion de la continuité | Maintenir les services en situation dégradée |
| Gestion de la sécurité | Protéger les données du SI |
| Gestion des fournisseurs | Encadrer les relations avec les prestataires |

### Les 3 sous-processus de la gestion de la capacité

| Sigle | Nom | Porte sur |
|---|---|---|
| **BCM** | Business Capacity Management | Besoins futurs du métier |
| **SCM** | Service Capacity Management | Performances actuelles des services |
| **CCM** | Component Capacity Management | Ressources disponibles des composants |

**SPOF** (*Single Point Of Failure*) : point unique de défaillance pouvant provoquer l'arrêt d'un service.

## 6. Les 4 P de la conception des services

| P | Rôle |
|---|---|
| **Personnes** | Utiliser les bonnes compétences et ressources humaines |
| **Processus** | Créer et faire évoluer les procédures |
| **Produits** | Choisir les outils et technologies adaptés |
| **Partenaires** | Sélectionner les fournisseurs et sous-traitants |

## 7. La gestion des niveaux de service

**SLA** (*Service Level Agreement*) : accord entre le fournisseur et le client définissant les niveaux de service attendus.

### Contenu d'un SLA

| | |
|---|---|
| Modalités de service | Support et heures d'ouverture |
| Disponibilité et performances | Changements et mise en production |
| Sécurité et continuité | Reporting et suivi |
| Coûts et prix | Date de démarrage et durée |
| Devoirs du client | |

### Les différents contrats

| Contrat | Nom | Entre qui |
|---|---|---|
| **SLA** | Service Level Agreement | Fournisseur ↔ client |
| **OLA** | Operational Level Agreement | Accord **interne** permettant de réaliser un SLA |
| **UC** | Underpinning Contract | Contrat avec un **prestataire externe** permettant de réaliser un SLA |

### Autres abréviations

| Sigle | Nom | Définition |
|---|---|---|
| **SLR** | Service Level Requirement | Expression des besoins du client |
| **SLM** | Service Level Manager | Responsable des niveaux de service |
| **SIP** | Service Improvement Program | Programme d'amélioration des services |

## 8. La disponibilité

La disponibilité dépend de 2 éléments : la **fiabilité** et la **maintenabilité**.

```
   Fiabilité                         Maintenabilité
   fonctionner durablement           être remis en fonctionnement
   avec un minimum d'incidents       après une panne
              \                     /
               \                   /
                   Disponibilité
```

| Terme | Définition |
|---|---|
| Résilience | Continuer à fonctionner malgré la panne d'un composant |
| Serviceability | Capacité à trouver des fournisseurs pour assurer le service |
| Recoverability | Capacité à se reconfigurer jusqu'au niveau de fonctionnement précédent |

## 9. La gestion de la continuité

| Sigle | Rôle |
|---|---|
| **BCP / PCA** | Maintenir les activités essentielles |
| **BCM** | Analyser et gérer les risques |
| **BIA** | Évaluer les impacts et pertes potentielles |
| **DRP / PRA** | Rétablir et reprendre l'informatique |

!!! tip "Différence importante"
    - **PCA** = **continuer** l'activité.
    - **PRA** = **remettre en marche** le système informatique.

!!! note "Deux BCM"
    Ici **BCM** = *Business Continuity Management* (continuité). Ne pas confondre avec le **BCM** de la gestion de la capacité (*Business Capacity Management*).

## 10. La gestion des fournisseurs

| Relation | Définition |
|---|---|
| Sous-traitance | Une entreprise externe prend en charge certaines activités |
| Cotraitance | Plusieurs organisations participent à l'activité |
| Partenariat | Engagement à long terme pour développer de nouvelles opportunités |
| ASP | Un fournisseur fournit un service via son propre SI et son réseau |

## 11. La gestion de la sécurité : les 5 principes

| Principe | Définition |
|---|---|
| **Disponibilité** | L'information est accessible quand nécessaire |
| **Confidentialité** | Seules les personnes autorisées accèdent aux informations |
| **Intégrité** | Les informations restent complètes et non altérées |
| **Authenticité** | Garantir la fiabilité des échanges et des identités |
| **Non-répudiation** | Impossible de nier avoir effectué une action |

## Exercices

**Exercice 1** : cite les 5 processus de la stratégie des services et le rôle de chacun.

??? success "Correction"
    Gestion de la stratégie (définir la stratégie selon le marché et les capacités), gestion du portefeuille (lister les services futurs, actuels, retirés), gestion des demandes (analyser les besoins actuels et futurs), gestion financière (analyser les coûts, définir les prix), gestion de la relation métier (relation de confiance avec les clients).

**Exercice 2** : quelle est la différence entre le portefeuille et le catalogue des services ?

??? success "Correction"
    Portefeuille = **tous** les services (futurs, actuels, retirés) · catalogue = services **actuellement proposés** aux clients.

**Exercice 3** : associe chaque P de la stratégie à son contenu : Perspective, Position, Plan, Pattern.

??? success "Correction"
    Perspective → vision et mission · Position → politiques et éléments différenciateurs · Plan → méthodes et exécution · Pattern → décisions et actions cohérentes dans le temps.

**Exercice 4** : classe ces dépenses en coût direct, indirect ou caché : loyer des locaux, achat des serveurs, utilisateurs mal formés qui appellent sans cesse le support.

??? success "Correction"
    Loyer = **indirect** · serveurs = **direct** · manque de formation = **caché**.

**Exercice 5** : que signifient ROI et TCO ? Comment calcule-t-on le prix d'un service ?

??? success "Correction"
    ROI = retour sur investissement (valeur produite par rapport à la dépense) · TCO = coût total de possession · **prix = coût + marge**.

**Exercice 6** : quels sont les rôles de la conception des services ? Que permettent de vérifier les indicateurs ?

??? success "Correction"
    Rôles : recueillir les exigences (SLR), définir la solution technique, identifier les contraintes du SI, définir les processus, définir les indicateurs.
    Indicateurs : évolution des données du service, respect de ce qui a été vendu, respect des SLA, efficacité et efficience.

**Exercice 7** : donne les 3 sous-processus de la gestion de la capacité. Qu'est-ce qu'un SPOF ?

??? success "Correction"
    BCM (besoins futurs du métier), SCM (performances actuelles des services), CCM (ressources des composants).
    SPOF = point unique de défaillance qui peut arrêter un service.

**Exercice 8** : SLA, OLA ou UC ? (a) contrat entre le service informatique et l'équipe réseau interne, (b) contrat avec l'hébergeur externe, (c) accord avec le client.

??? success "Correction"
    (a) **OLA** · (b) **UC** · (c) **SLA**.

**Exercice 9** : cite 5 éléments du contenu d'un SLA.

??? success "Correction"
    Parmi : modalités de service, disponibilité et performances, sécurité et continuité, coûts et prix, devoirs du client, support et heures d'ouverture, changements et mise en production, reporting et suivi, date de démarrage et durée.

**Exercice 10** : de quoi dépend la disponibilité ? Définis la résilience.

??? success "Correction"
    De la **fiabilité** (fonctionner durablement avec un minimum d'incidents) et de la **maintenabilité** (être remis en fonctionnement après une panne).
    Résilience = continuer à fonctionner malgré la panne d'un composant.

**Exercice 11** : un incendie détruit la salle serveurs. Qu'est-ce qui relève du PCA, qu'est-ce qui relève du PRA ?

??? success "Correction"
    **PCA** : continuer l'activité malgré tout (mode dégradé, travail sur un autre site…).
    **PRA** : remettre en marche le système informatique (restaurer les serveurs, les données).

**Exercice 12** : cite les 5 principes de la sécurité. Lequel garantit qu'un utilisateur ne peut pas nier avoir envoyé un message ?

??? success "Correction"
    Disponibilité, confidentialité, intégrité, authenticité, non-répudiation → la **non-répudiation**.

**Exercice TP 1 – Stratégie** : on étudie le service « accueil d'un nouveau commercial itinérant » (portable, dock, écran, téléphone IP, smartphone). L'entreprise a un domaine AD, une messagerie Microsoft 365, GLPI et une entrée par badge. Identifie les éléments non matériels nécessaires et ce qu'il faut pour que le matériel fonctionne.

??? success "Correction"
    - Non matériel : compte **Active Directory**, compte **Microsoft 365**, compte **GLPI**, **badge**, identifiant **IPBX** (téléphone), abonnement smartphone.
    - Pour le matériel : bureau et fauteuil, **prises électriques** et **prises réseau** disponibles et paramétrées (switch).
    - Avant livraison, tout vérifier : mobilier installé, prises OK, ordinateur prêt, comptes créés, téléphone prêt, badge créé.

**Exercice TP 2 – Conception** : détaille les grandes étapes de ce service, dans l'ordre.

??? success "Correction"
    1. Vérifier la disponibilité du matériel (commander si besoin).
    2. Sortir le matériel du stock, vérifier l'étiquetage, **mettre à jour le CMS**.
    3. Installer le mobilier.
    4. Vérifier les prises électriques.
    5. Vérifier les prises réseau (identifiées, connectées au switch).
    6. Vérifier le paramétrage des ports du switch.
    7. Créer le compte Active Directory.
    8. Créer le compte Microsoft 365.
    9. Créer le compte GLPI.
    10. Créer le badge.
    11. Créer le numéro de téléphone.
    12. Préparer et tester le matériel (déploiement de l'OS par WDS/PXE, logiciels, antivirus, VPN).
    13. Livrer et installer sur site, tester (DHCP, GPO, imprimantes).
