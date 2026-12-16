---
tags:
  - GLPI
---

# Module 6 – Présentation des plugins – Inventaire avec FusionInventory

!!! abstract "En bref"
    - **Plugin** : extension qui ajoute des fonctionnalités à GLPI sans modifier le logiciel de base.
    - Installation **manuelle** (dossier `plugins`) ou par le **Marketplace** (clé d'enregistrement).
    - **FusionInventory** : automatise l'inventaire grâce à des **agents** qui communiquent avec le serveur GLPI.
    - **Data Injection** : import massif depuis un fichier **.csv**.

## 1. Les plugins

**Plugin** : extension permettant d'**ajouter des fonctionnalités** à GLPI **sans modifier le logiciel de base**.

- **Domaines** : inventaire, réseau, rapports, HelpDesk, gestion administrative et importation.
- **Catalogue** : `plugins.glpi-project.org`

### Installation

| Méthode | Étapes |
|---|---|
| **Manuelle** | Télécharger et extraire dans `GlpiInstallationDir/plugins`, puis **Configuration → Plugins** → installer et activer |
| **Marketplace** | Récupérer une **clé d'enregistrement**, l'ajouter dans **Configuration → Générale**, puis installer depuis le Marketplace |

Clé d'enregistrement : `services.glpi-network.com/register`

!!! danger "Attention"
    Vérifier la **compatibilité** des plugins avec la **version de GLPI**, notamment lors des **mises à jour**.

## 2. FusionInventory

**Objectif :** **automatiser** l'inventaire et la gestion du parc informatique.

| Fonction | Rôle |
|---|---|
| **Inventaire automatique** | Recenser les équipements |
| **Push / Pull** | Déployer des applications |
| **Collecte** | Récupérer des informations |
| **SNMP** | Inventorier les équipements réseau à distance |
| **Découverte réseau** | Détecter les équipements |
| **Wake-on-LAN** | Réveiller les machines à distance |

### Fonctionnement client / serveur

```mermaid
flowchart TB
    W(["🖥️ Windows<br/>Agent"]) --> S
    L(["🖥️ Linux<br/>Agent"]) --> S
    M(["🖥️ macOS / Android<br/>Agent"]) -- "HTTP/XML" --> S
    S(["Serveur GLPI<br/>Plugin FusionInventory"]) --> B[("Base de données")]
    classDef agent fill:#f0629222,stroke:#f06292,stroke-width:2px
    classDef serveur fill:#ffb74d33,stroke:#ffb74d,stroke-width:2px
    classDef bdd fill:#fff17633,stroke:#fdd835,stroke-width:2px
    class W,L,M agent
    class S serveur
    class B bdd
```

L'**agent** communique **régulièrement** avec le serveur. Le serveur peut également déclencher une **communication anticipée**.

### Préparation de l'inventaire

Avant l'importation, préparer les **règles d'affectation** des **lieux**, des **entités** et des **utilisateurs**, ainsi que les **dictionnaires** et **listes noires** pour limiter les données inutiles.

### Les règles FusionInventory

Chemin : **Administration → Fusion → Règles**

| Règle | Rôle |
|---|---|
| **Informations d'ordinateur** | Actualiser les informations |
| **Lieu** | Affecter automatiquement un lieu |
| **Entité ordinateur** | Affecter automatiquement une entité |
| **Import et liaison des matériels** | Identifier les équipements et éviter les doublons |
| **Matériels ignorés** | Lister les équipements non importés |

## 3. Data Injection

**Objectif :** **importer massivement** des données depuis un fichier **.csv**.

| Importation possible | Importation impossible |
|---|---|
| Équipements et composants | Logiciels |
| Utilisateurs et groupes | Versions de logiciels |
| Entités | Licences |
| Contrats et fournisseurs | Tickets et catégories HelpDesk |
| Contacts et documents | Base de connaissances |
| Informations financières | |
| Ports réseau | |
| Types de cartouches et consommables | |

L'**ordre de création** et les **droits de l'utilisateur** doivent être respectés.
Exemple : **Fabricant → Composant → Ordinateur**.

### Procédure d'importation

1. Créer un **modèle d'importation**.
2. Charger le **CSV avec ses en-têtes**.
3. **Associer les colonnes** aux champs GLPI.
4. Importer le **fichier CSV rempli**.

**Encodage du CSV** : **UTF-8** ou **ISO-8859-1**, selon l'encodage réel du fichier.

## Exercices

**Exercice 1** : qu'est-ce qu'un plugin ? Où trouve-t-on le catalogue ?

??? success "Correction"
    Une extension qui ajoute des fonctionnalités à GLPI **sans modifier le logiciel de base**. Catalogue : `plugins.glpi-project.org`.

**Exercice 2** : installe un plugin à la main. Donne les étapes.

??? success "Correction"
    Télécharger l'archive et l'extraire dans `GlpiInstallationDir/plugins`, puis **Configuration → Plugins** → installer, puis activer.

**Exercice 3** : que faut-il avant d'installer un plugin depuis le Marketplace ?

??? success "Correction"
    Une **clé d'enregistrement** (`services.glpi-network.com/register`), à ajouter dans **Configuration → Générale**.

**Exercice 4** : tu vas mettre GLPI à jour. Que dois-tu vérifier côté plugins ?

??? success "Correction"
    Leur **compatibilité** avec la nouvelle version de GLPI.

**Exercice 5** : quelle fonction de FusionInventory utilises-tu pour (a) inventorier un switch à distance, (b) allumer un PC éteint, (c) déployer une application ?

??? success "Correction"
    (a) **SNMP**, (b) **Wake-on-LAN**, (c) **Push / Pull**.

**Exercice 6** : explique le fonctionnement client / serveur de FusionInventory.

??? success "Correction"
    Un **agent** (Windows, Linux, macOS / Android) est installé sur chaque machine. Il envoie l'inventaire en **HTTP/XML** au **serveur GLPI** qui a le **plugin FusionInventory**, qui l'enregistre dans la **base de données**. L'agent communique régulièrement, et le serveur peut déclencher une communication anticipée.

**Exercice 7** : que faut-il préparer avant le premier import d'inventaire ?

??? success "Correction"
    Les **règles d'affectation** des lieux, entités et utilisateurs, ainsi que les **dictionnaires** et **listes noires** pour limiter les données inutiles.

**Exercice 8** : quelle règle FusionInventory évite les doublons ? Laquelle place automatiquement un PC dans la bonne entité ?

??? success "Correction"
    **Import et liaison des matériels** pour les doublons. **Entité ordinateur** pour l'entité. Chemin : Administration → Fusion → Règles.

**Exercice 9** : peut-on importer avec Data Injection (a) des utilisateurs, (b) des licences, (c) des ports réseau, (d) des tickets ?

??? success "Correction"
    (a) Oui, (b) non, (c) oui, (d) non.

**Exercice 10** : tu veux importer des ordinateurs avec leurs composants. Dans quel ordre crées-tu les données ?

??? success "Correction"
    **Fabricant → Composant → Ordinateur**, en respectant les droits de l'utilisateur.

**Exercice 11** : donne les 4 étapes d'une importation avec Data Injection. Quel encodage choisir pour le CSV ?

??? success "Correction"
    1. Créer un modèle d'importation. 2. Charger le CSV avec ses en-têtes. 3. Associer les colonnes aux champs GLPI. 4. Importer le fichier CSV rempli. Encodage : **UTF-8** ou **ISO-8859-1**, selon l'encodage réel du fichier.
