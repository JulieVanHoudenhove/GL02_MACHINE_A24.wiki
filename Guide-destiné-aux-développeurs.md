# Guide destiné aux développeurs

Ce guide décrit l’organisation du code et propose des pistes d’évolution pour le logiciel.

- [Accueil du wiki](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki)
- [Guide de démarrage utilisateur](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki/Guide-de-d%C3%A9marrage-utilisateur)
- [Guide de développement et de maintenance](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki/Guide-destin%C3%A9-aux-d%C3%A9veloppeurs) (ici)
- [Cahier de recette](https://drive.google.com/file/d/1OPVE2cyAf7u-UHy0ugzt3eqfyx78qwaW/view?usp=drive_link)

---

## Organisation du Code

### 1. **main.js**

- **Rôle** : Point d’entrée principal de l’application.
- **Responsabilités** :
  - Charger le menu principal interactif.
  - Gérer les interactions utilisateur.

### 2. **fonctions.js**

- **Rôle** : Contient les fonctions principales pour manipuler les fichiers GIFT, vérifier les examens et effectuer les simulations.
- **Responsabilités** :
  - Recherche et affichage des questions.
  - Validation des fichiers d’examens.
  - Analyse et comparaison de profils.

---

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

## Contribution

Pour contribuer au projet :

- Forkez le dépôt.
- Créez une branche pour votre fonctionnalité ou correctif.
- Soumettez une Pull Request avec une description claire des modifications.

Pour toute question, consultez la section [Issues](https://github.com).

