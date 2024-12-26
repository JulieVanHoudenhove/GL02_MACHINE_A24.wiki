# Guide de Démarrage Utilisateur

Ce guide vous accompagne pour démarrer avec l'utilitaire de gestion de tests éducatifs SRYEM. Vous y trouverez des exemples d'utilisation des principales fonctions offertes par le logiciel.

---

## Prérequis

- **Node.js** : Assurez-vous que Node.js est installé sur votre machine.
- **Dépendances** : Installez les dépendances avec la commande suivante dans le répertoire du projet :
  ```bash
  npm install
  ```
- **Dossier des examens** : Un répertoire `./examens` doit contenir vos fichiers GIFT pour être utilisés par l’application.

---

## Lancer l’Application

Pour lancer l’utilitaire, utilisez la commande suivante :

```bash
node main.js
```

Une fois lancé, un menu interactif vous guidera à travers les différentes fonctionnalités.

---

## Fonctionnalités Principales

### 1. **Recherche et Visualisation de Questions**

- Naviguez vers l’option "Rechercher une question dans la banque de questions".
- Entrez des critères de recherche tels que des mots-clés ou des types de questions.
- Visualisez les résultats et choisissez les questions à inclure dans votre examen.

### 2. **Création d’un Fichier GIFT**

- Accédez à l’option "Créer un examen".
- Sélectionnez les questions préalablement recherchées.
- Sauvegardez l’examen au format GIFT dans le répertoire d’exportation.

### 3. **Simulation d’Examen**

- Choisissez "Simuler la passation d’un examen".
- Chargez un fichier GIFT et passez à la simulation des questions.
- Répondez aux questions et consultez le bilan à la fin de la simulation.

### 4. **Vérification de Validité d’un Examen**

- Lancez "Vérifier la validité des questions".
- Le système identifiera les erreurs telles que des questions dupliquées ou un nombre incorrect de questions.

### 5. **Comparaison de Profils d’Examen**

- Utilisez "Comparer le profil d’un examen".
- Sélectionnez jusqu’à 3 fichiers de référence pour comparer les types de questions.
- Visualisez un rapport et un graphique d’analyse.

---

## Exemple d'Utilisation

Pour créer un examen :

1. Recherchez des questions pertinentes.
2. Ajoutez-les à votre sélection.
3. Utilisez l’option "Créer un examen" pour générer un fichier GIFT.

