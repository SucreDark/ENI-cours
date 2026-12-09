---
tags:
  - Sensibilisation ITIL et Gestion de parc
---

# Module 7 – Les publications centrales : amélioration continue des services

!!! abstract "En bref"
    - **CSI** = *Continual Service Improvement* : améliorer en permanence la qualité des services et leur rentabilité.
    - Indicateurs : **KPI** (mesurer les résultats), **CSF** (facteur clé de succès), **baseline** (état de référence).
    - 3 types de métriques : **technique**, **processus**, **service**.
    - **Roue de Deming (PDCA)** : Plan → Do → Check → Act, en boucle.

## 1. L'amélioration continue des services (CSI)

**CSI** : *Continual Service Improvement*.

**Objectif :** améliorer en permanence la **qualité des services** informatiques et leur **rentabilité**.

**Ses objectifs :**

- Analyser les résultats des contrats (**SLA**, **OLA**, **UC**).
- Identifier et mettre en œuvre les actions d'amélioration.
- Améliorer l'**efficience** (réduire les coûts sans diminuer la qualité).
- Améliorer la relation client.
- Vérifier l'efficacité des méthodes de gestion.

**Ses missions :**

- Analyser les évolutions et les tendances.
- Réaliser des enquêtes de satisfaction et des audits internes.
- Proposer des actions d'amélioration.
- Réaliser des revues d'amélioration continue.

## 2. Les indicateurs d'amélioration

| Terme | Signification | Rôle |
|---|---|---|
| **KPI** | Key Performance Indicator | Indicateur clé de performance permettant de **mesurer les résultats** |
| **CSF** | Critical Success Factor | Facteur clé de succès, **indispensable pour atteindre un objectif** |
| **Baseline** | Base de référence | **État de référence** permettant de comparer les résultats dans le temps |

**Exemple :** améliorer la disponibilité d'un serveur.

- **CSF** : garantir la disponibilité du serveur.
- **KPI** : pourcentage de disponibilité du serveur.
- **Baseline** : disponibilité initiale de 95 %, avant amélioration.

### Les 3 types de métriques

Une **métrique** est une mesure permettant d'évaluer un élément du SI.

| Métrique | Ce qu'elle mesure | Exemple |
|---|---|---|
| **Technique** | Les composants informatiques | CPU / RAM / stockage |
| **Processus** | La performance des processus | Temps moyen de résolution des incidents |
| **Service** | La qualité du service fourni | Taux de disponibilité du service |

!!! tip "À retenir"
    Les métriques **techniques** sont destinées aux **équipes internes**, tandis que les métriques de **service** sont communiquées au **client**.

## 3. La roue de Deming (PDCA)

La roue de Deming est une méthode d'amélioration continue basée sur **quatre étapes qui se répètent en boucle**.

<div class="pdca" markdown="0">
  <div class="q plan"><b>PLAN</b><span>planifier</span></div>
  <div class="q do"><b>DO</b><span>réaliser</span></div>
  <div class="q act"><b>ACT</b><span>ajuster</span></div>
  <div class="q check"><b>CHECK</b><span>vérifier</span></div>
  <div class="centre">PDCA<br>amélioration<br>continue</div>
  <div class="fleche">↻</div>
</div>

| Étape | Rôle | Exemple |
|---|---|---|
| <span class="nuage rose">**PLAN**</span> | Planifier les objectifs et les actions | Réduire la lenteur d'un serveur |
| <span class="nuage bleu">**DO**</span> | Mettre en œuvre les actions | Augmenter la RAM |
| <span class="nuage orange">**CHECK**</span> | Vérifier et mesurer les résultats | Mesurer le temps de réponse |
| <span class="nuage vert">**ACT**</span> | Corriger, ajuster ou standardiser les améliorations | Valider la configuration ou poursuivre l'optimisation |

Une fois le cycle terminé, **on recommence** pour continuer à améliorer le service.

## Exercices

**Exercice 1** : que signifie CSI ? Quel est son objectif ?

??? success "Correction"
    Continual Service Improvement : améliorer en permanence la qualité des services informatiques et leur rentabilité.

**Exercice 2** : cite 3 objectifs et 2 missions de l'amélioration continue.

??? success "Correction"
    Objectifs : analyser les résultats des contrats (SLA, OLA, UC), identifier et mettre en œuvre les actions d'amélioration, améliorer l'efficience, améliorer la relation client, vérifier l'efficacité des méthodes de gestion. Missions : analyser les évolutions et tendances, enquêtes de satisfaction et audits internes, proposer des actions d'amélioration, revues d'amélioration continue.

**Exercice 3** : objectif « réduire le temps de résolution des incidents », aujourd'hui à 6 h en moyenne. Donne le CSF, le KPI et la baseline.

??? success "Correction"
    CSF : garantir une résolution rapide des incidents · KPI : temps moyen de résolution des incidents · baseline : 6 h en moyenne avant amélioration.

**Exercice 4** : quel type de métrique ? (a) taux d'utilisation de la RAM, (b) taux de disponibilité du service mail, (c) nombre de tickets résolus dans les délais.

??? success "Correction"
    (a) technique · (b) service · (c) processus.

**Exercice 5** : quelles métriques communique-t-on au client ?

??? success "Correction"
    Les métriques de **service**. Les métriques techniques restent pour les équipes internes.

**Exercice 6** : remets dans l'ordre et associe : mesurer le temps de réponse, augmenter la RAM, valider la configuration, réduire la lenteur d'un serveur.

??? success "Correction"
    PLAN : réduire la lenteur d'un serveur → DO : augmenter la RAM → CHECK : mesurer le temps de réponse → ACT : valider la configuration ou poursuivre l'optimisation. Puis on recommence.
