# Guide de Développement et Maintenance

Ce guide décrit l’organisation du code et propose des pistes d’évolution pour le logiciel.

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

