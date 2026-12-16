---
tags:
  - GLPI
---

# Module 3 – Gestion de parc – Inventaire informatique

!!! abstract "En bref"
    - **Inventaire** : recenser et gérer les ressources informatiques de l'entreprise.
    - **Plan de nommage** : nomenclature pour identifier et retrouver facilement un équipement (ex. `PC-DIR-202203-012`).
    - Éléments d'inventaire : ordinateurs, composants, logiciels et licences, connexions, autres équipements.
    - **Cartouches et consommables** : stocks, compatibilité, fin de vie, seuils d'alerte.
    - **Centres de données**, **réservations** et **gabarits** (`<PC-DIR-####>`).

## 1. L'inventaire informatique

**Objectif :** recenser et gérer les ressources informatiques de l'entreprise.

GLPI permet de gérer :

- les matériels, composants et connexions réseau ;
- les systèmes d'exploitation, logiciels et licences ;
- le cycle de vie et l'historique des équipements ;
- les informations administratives et financières ;
- les réservations de matériel.

## 2. Le plan de nommage

Nomenclature permettant d'**identifier** et de **retrouver facilement** un équipement.

Exemple : **`PC-DIR-202203-012`**

| Partie | Signification |
|---|---|
| `PC` | Type : ordinateur fixe |
| `DIR` | Service : direction |
| `202203` | Achat : mars 2022 |
| `012` | Numéro de l'équipement |

## 3. Les éléments d'inventaire

### Les ordinateurs

Chemin : **Parc → Ordinateurs**

- Le champ **type** différencie les ordinateurs **fixes**, **portables** et **serveurs**.
- Création **manuelle**, **par gabarit** ou par **inventaire automatique**.

### Les composants

Chemin : **Configuration → Composants**

- Ce ne sont **pas des intitulés**, mais ils possèdent des **champs de type intitulé**.
- La liste des **types de composants** est **fixe**.
- Limités à **leur entité**, avec **récursivité** possible.
- **Inventaire automatique** possible.

### Les logiciels et licences

```mermaid
flowchart TB
    A(["Catégorie<br/>Bureautique"]) --> B(["Logiciel<br/>Office + éditeur"])
    B --> C(["Version<br/>365 ProPlus + OS"])
    C --> D(["Licence<br/>Nombre, logiciel, éditeur"])
    D --> E(["Affectation à un ordinateur"])
```

### Les connexions

| Connexion | Principe |
|---|---|
| **Directe** | Liaison physique : USB, HDMI, série… |
| **Réseau** | Liaison entre les **ports réseau** des équipements |

Un **port réseau** possède :

- un **type** : Ethernet, Wi-Fi, fibre, agrégation… ;
- un **nom** et un **numéro** ;
- une **IP**, un **domaine**, un **nom réseau**, un **VLAN** ;
- une association possible à une **carte réseau**.

Les **prises réseau** sont associées à un **lieu**.

```mermaid
flowchart LR
    A(["🖥️ Ordinateur<br/>port 1"]) --- B(["🔌 Prise réseau<br/>p001-S331"]) --- C(["Switch<br/>eth01"])
```

### Les autres équipements

| Équipement | Exemples / infos |
|---|---|
| **Moniteur** | Taille, connectiques |
| **Matériel réseau** | Switch, routeur, firewall, borne Wi-Fi |
| **Imprimante** | Connexions, cartouches |
| **Téléphone** | Fixe, portable, combiné |
| **Périphérique** | Matériel sans catégorie dédiée |

| Gestion | Principe |
|---|---|
| **Unitaire** | Chaque équipement est géré **individuellement** |
| **Globale** | Plusieurs équipements sont représentés par **une même fiche** |

## 4. Cartouches et consommables

Gestion des **stocks**, de la **compatibilité**, de la **fin de vie** et des **seuils d'alerte**.

```mermaid
flowchart TB
    A(["Créer un modèle d'imprimante"]) --> B(["Créer un modèle de cartouche"])
    B --> C(["Associer les modèles compatibles"])
    C --> D(["Ajouter les cartouches au stock"])
    D --> E(["Installer les cartouches"])
    classDef violet fill:#b388ff22,stroke:#b388ff,stroke-width:2px
    class A,B,C,D,E violet
```

## 5. Les centres de données

**Représentation physique** de l'infrastructure informatique.

<pre class="arbre" markdown="0"><span class="surl-bleu">Datacenter</span>
├── <span class="surl-bleu">Salle serveur 1</span>
│   ├── <span class="surl-bleu">Baie (ex : 42U)</span>
│   │   ├── <span class="surl-bleu">Serveurs</span>
│   │   ├── <span class="surl-bleu">Switchs</span>
│   │   └── <span class="surl-bleu">Équipements électriques</span>
│   └── <span class="surl-bleu">Baie 2</span>
└── <span class="surl-bleu">Salle serveur 2</span></pre>

## 6. Les réservations

| Action | Effet |
|---|---|
| **Autoriser** | Activer les réservations |
| **Rendre indisponible** | Bloquer les nouvelles réservations |
| **Rendre disponible** | Rétablir les réservations |
| **Ne pas autoriser** | Désactiver les réservations |

## 7. Les gabarits

**Gabarit** : modèle **prérempli** permettant de créer rapidement plusieurs équipements similaires.

Certains champs (identifiés par une **baguette magique**) permettent une **incrémentation automatique**.

| Symbole | Rôle | Symbole | Rôle |
|---|---|---|---|
| `< >` | Délimiteurs du format | `X` | Caractère fixe |
| `#` | Chiffre à incrémenter | `\Y` | Année sur 4 chiffres |
| `\y` | Année sur 2 chiffres | `\m` | Mois |
| `\d` | Jour | | |

Exemple de gabarit : **`<PC-DIR-####>`**

```mermaid
flowchart TB
    G(["Gabarit<br/>&lt;PC-DIR-####&gt;"]) --> P1(["🖥️ PC-DIR-0001"])
    G --> P2(["🖥️ PC-DIR-0002"])
    G --> P3(["🖥️ PC-DIR-0003"])
    classDef orange fill:#ffb74d33,stroke:#ffb74d,stroke-width:2px
    classDef jaune fill:#fff17633,stroke:#fdd835,stroke-width:2px
    class G orange
    class P1,P2,P3 jaune
```

Les **champs communs** sont notamment : nom, lieu, statut, type, fabricant, modèle, numéro d'inventaire, responsable, utilisateur et groupe.

## Exercices

**Exercice 1** : quel est l'objectif de l'inventaire informatique ? Cite 3 choses que GLPI permet de gérer.

??? success "Correction"
    Recenser et gérer les ressources informatiques de l'entreprise. GLPI gère : matériels, composants et connexions réseau ; OS, logiciels et licences ; cycle de vie et historique ; infos administratives et financières ; réservations de matériel.

**Exercice 2** : décode le nom `PC-DIR-202203-012`.

??? success "Correction"
    `PC` = ordinateur fixe, `DIR` = service direction, `202203` = acheté en mars 2022, `012` = numéro de l'équipement.

**Exercice 3** : crée un nom pour un ordinateur fixe du service direction acheté en janvier 2024, équipement n° 5, en suivant le même plan de nommage.

??? success "Correction"
    `PC-DIR-202401-005`

**Exercice 4** : où gère-t-on les ordinateurs dans GLPI ? Quel champ distingue un portable d'un serveur ? De quelles façons peut-on les créer ?

??? success "Correction"
    **Parc → Ordinateurs**. Le champ **type**. Création manuelle, par gabarit ou par inventaire automatique.

**Exercice 5** : vrai ou faux ? Les composants sont des intitulés et on peut créer de nouveaux types de composants.

??? success "Correction"
    **Faux.** Ce ne sont pas des intitulés (ils ont des champs de type intitulé) et la liste des types de composants est **fixe**.

**Exercice 6** : remets dans l'ordre : licence, version, catégorie, affectation à un ordinateur, logiciel.

??? success "Correction"
    Catégorie → Logiciel → Version → Licence → Affectation à un ordinateur.

**Exercice 7** : quelle différence entre une connexion directe et une connexion réseau ? Cite 3 informations d'un port réseau.

??? success "Correction"
    **Directe** : liaison physique (USB, HDMI, série…). **Réseau** : liaison entre les ports réseau des équipements. Un port réseau a un type, un nom et un numéro, une IP, un domaine, un nom réseau, un VLAN, et peut être associé à une carte réseau.

**Exercice 8** : 200 souris identiques : gestion unitaire ou globale ? Pourquoi ?

??? success "Correction"
    **Globale** : plusieurs équipements représentés par une même fiche. La gestion unitaire gère chaque équipement individuellement.

**Exercice 9** : donne les 5 étapes pour gérer les cartouches d'une nouvelle imprimante.

??? success "Correction"
    Créer un modèle d'imprimante → créer un modèle de cartouche → associer les modèles compatibles → ajouter les cartouches au stock → installer les cartouches.

**Exercice 10** : un PC est en réparation, tu veux empêcher qu'on le réserve sans perdre les réservations en cours. Quelle action choisis-tu ?

??? success "Correction"
    **Rendre indisponible** : ça bloque les nouvelles réservations. Ensuite **Rendre disponible** pour les rétablir.

**Exercice 11** : écris un gabarit qui nomme les portables du service direction `PORT-DIR-` suivis de 3 chiffres incrémentés. Que donnent les 2 premiers ?

??? success "Correction"
    `<PORT-DIR-###>` → `PORT-DIR-001`, `PORT-DIR-002`.

**Exercice 12** : que signifient `#`, `\y` et `\m` dans un gabarit ?

??? success "Correction"
    `#` : chiffre à incrémenter. `\y` : année sur 2 chiffres. `\m` : mois.
