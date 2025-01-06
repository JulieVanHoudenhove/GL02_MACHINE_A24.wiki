# Guide destiné aux développeurs

Ce guide décrit l’organisation du code et propose des pistes d’évolution pour le logiciel.

- [Accueil du wiki](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki)
- [Guide de démarrage utilisateur](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki/Guide-de-d%C3%A9marrage-utilisateur)
- [Guide destiné aux développeurs](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki/Guide-destin%C3%A9-aux-d%C3%A9veloppeurs) (ici)
- [Cahier de recette](https://drive.google.com/file/d/1OPVE2cyAf7u-UHy0ugzt3eqfyx78qwaW/view?usp=drive_link)

## Organisation du Code

### 1. **main.js**
- **Rôle** : Point d'entrée principal de l'application.
- **Responsabilités** :
  - Initialisation de l'application.
  - Affichage du menu interactif.
  - Gestion des flux utilisateur.

### 2. **fonctions.js**
- **Rôle** : Fournit les fonctions utilitaires principales.
- **Responsabilités** :
  - Manipulation et validation des fichiers GIFT.
  - Recherche de questions et ajout à des examens.
  - Gestion des simulations et des scores.

### 3. **graphGenerator.js**
- **Rôle** : Génération de graphiques.
- **Responsabilités** :
  - Créer des visualisations (histogrammes, graphiques en barres, etc.) pour analyser les profils d'examens.

### 4. **parser.js**
- **Rôle** : Parseur de fichiers GIFT.
- **Responsabilités** :
  - Lire et interpréter les fichiers GIFT.
  - Vérifier leur structure et leur conformité aux standards.

### 5. **function.test.js**
- **Rôle** : Contient des tests unitaires.
- **Responsabilités** :
  - Vérifier le bon fonctionnement des fonctions critiques.
  - Détecter les régressions lors des évolutions du code.

## Structure des Fichiers

```bash
├── /examens             # Dossier contenant les examens créés
├── /node_modules        # Modules node nécessaires au fonctionnement du programme
├── /questions           # Questions pré-enregistrées pour les examens
├── .gitignore           # Fichier contenant les exceptions à ne pas commit sur le dépôt
├── contact.vcf          # Fichier VCard généré grâce au programme
├── fonctions.js         # Fonctions principales (création, recherche, etc.)
├── function.test.js     # Fichier contenant les tests unitaires
├── graphGenerator.js    # Générateur de graphiques
├── main.js              # Point d'entrée de l'application
├── package-lock.json    # Packages node
├── package.json         # Packages node
├── parser.js            # Parseur de fichiers GIFT
├── README.md            # Documentation
└── temp_examen.json     # Fichier temporaire créé lors de la création d'un examen via le programme
```

## Formats Pris en Charge

### Format GIFT
Les questions doivent suivre le format standard GIFT. Exemple :
```bash
::Titre de la question:: Quelle est la capitale de la France ? {
    =Paris
    ~Lyon
    ~Marseille
    ~Nice
}
```

### Format VCard
Les fiches contact sont générées au format VCard standard `(.vcf)`. Exemple :
```bash
BEGIN:VCARD
N:TORREILLES
FN:Théo TORREILLES
EMAIL:theo.torreilles@utt.fr
TEL:WORK:+33123456789
TEL:HOME:+33678901234
ADR:HOME:10 Rue des Fleurs;Paris;;75000;France
ORG:Université de Technologie de Troyes
ROOM:X007
END:VCARD
```

## Pistes d’Évolution

### 1. **Interface Graphique (GUI)**
- Proposer une version graphique pour rendre l’utilitaire plus accessible aux enseignants moins à l’aise avec les interfaces en ligne de commande.

### 2. **Extension des Formats Supportés**
- Ajouter la compatibilité avec d’autres formats d’évaluation, comme XML ou JSON, pour faciliter l’intégration avec d’autres plateformes.

### 3. **Tests Unitaires et Intégration**
- Créer une suite de tests pour valider le bon fonctionnement des fonctions critiques, telles que la validation des fichiers ou la simulation.

### 4. **Mode Collaboratif**
- Permettre à plusieurs utilisateurs de travailler simultanément sur un même examen, avec un système de synchronisation.

### 5. **Localisation Multilingue**
- Ajouter le support de plusieurs langues (anglais, espagnol, etc.) pour un usage international.

---

**Session :** GL02 Automne 2024 - Hackers
