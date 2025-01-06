# Guide de démarrage utilisateur

Ce guide vous accompagne pour démarrer avec l'utilitaire de gestion de tests éducatifs SRYEM. Vous y trouverez des exemples d'utilisation des principales fonctions offertes par le logiciel.

- [Accueil du wiki](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki)
- [Guide de démarrage utilisateur](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki/Guide-de-d%C3%A9marrage-utilisateur) (ici)
- [Guide de développement et de maintenance](https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24/wiki/Guide-destin%C3%A9-aux-d%C3%A9veloppeurs)
- [Cahier de recette](https://drive.google.com/file/d/1OPVE2cyAf7u-UHy0ugzt3eqfyx78qwaW/view?usp=drive_link)

## Prérequis
Avant d'utiliser l'application, assurez-vous d'avoir installé :
- **Node.js** : [Télécharger Node.js](https://nodejs.org/).
- **npm** : Gestionnaire de paquets Node.js.

## Installation

Clonez le dépôt et installez les dépendances :
```bash
# Cloner le dépôt
git clone https://github.com/JulieVanHoudenhove/GL02_MACHINE_A24

# Accéder au répertoire
cd GL02_MACHINE_A24

# Installer les dépendances
npm install
```
Un répertoire `./examens` doit contenir un fichier GIFT qui est présent pour vous permettre de tester les fonctionnalités de l'application.

## Utilisation

Lancer l'application avec la commande :
```bash
node main.js
```

Une fois lancé, un menu interactif vous guidera à travers les différentes fonctionnalités. Il vous suffit d'indiquer le numéro de l'option que vous souhaitez utiliser.
```
--- Menu Principal ---
1. Rechercher une question
2. Créer un examen
3. S'identifier
4. Simuler la passation d'un examen
5. Comparer le profil d'un examen
6. Dresser le profil d'un examen
7. Quitter

Choisissez une option : 
```

## Détail des Fonctionnalités Principales

### 1. **Recherche de Questions**

- Accédez à "Rechercher une question" (option `1`).
- Entrez des critères de recherche (en indiquant le numéro) de votre question tels que des mots-clés, des types de questions ou même afficher la liste de toutes les questions.

```
Choisissez une option : 1

--- Recherche de questions ---
1. Mot-clé (par exemple : 'Mathématiques')
2. Type de question (Choix Multiple, Vrai/Faux, Correspondance, Mot Manquant, Numerique, Question Ouverte)
3. Afficher toutes les questions

Entrez le numéro de votre choix : 1
Entrez un mot-clé pour rechercher : Mathématiques
1. Question 18 (Type : Vrai/Faux)

Entrez le numéro pour voir les détails ou 'exit' pour revenir : 1

--- Détails de la question ---
::Question 18::Les mathématiques sont amusantes ? {
TRUE
FALSE
}
```

- Visualisez les résultats et choisissez si vous voulez inclure la question dans votre examen en indiquant _oui_ ou _non_

```
Voulez-vous ajouter cette question à l'examen ? (oui/non) : oui

Question ajoutée à l'examen !
```

---

### 2. **Création d'Examens**

**Pré requis :** Votre examen doit contenir entre 15 et 20 questions sinon le fichier GIFT ne pourra pas être généré. Vous aurez le message suivant :
```
--- Menu Principal ---
1. Rechercher une question
2. Créer un examen
3. S'identifier
4. Simuler la passation d'un examen
5. Comparer le profil d'un examen
6. Dresser le profil d'un examen
7. Quitter

Choisissez une option : 2

Votre examen ne contient pas entre 15 et 20 questions, veuillez corriger cela. Actuellement : 2
```

- Accédez à l’option "Créer un examen" en indiquant `2`. La vérification de la conformité des données pour la création de l'examen se fait automatiquement.
- Vous pouvez choisir le nom du fichier et la sauvegarde de l’examen au format GIFT dans le répertoire d’exportation ( le répertoire examens) est automatique.

_Extrait d'une génération de fichier GIFT_
<img width="1003" alt="Capture d’écran 2024-12-26 à 18 32 49" src="https://github.com/user-attachments/assets/10e1a7df-0a67-4273-b7ef-869ec38a0a19" />

---

### 3. Identification

- Accédez à l'option "S'identifier" pour générer un fichier au format VCard en indiquant `3`.
- Complétez les champs avec les informations que vous souhaitez. Il faut faire attention à bien rentrer les données de manière valide, sous le bon format.

_Exemple d'utilisation_
```
Choisissez une option : 3
Entrez votre nom : Johnson
Entrez votre prénom : Mia
Entrez votre email : mia.johnson@utt.fr
Entrez votre téléphone professionnel sous format +33 : 0102030405
Le numéro de téléphone professionnel est invalide. Il doit commencer par +33 et être suivi de 9 chiffres.
Entrez votre téléphone professionnel sous format +33 : +33123456789
Entrez votre téléphone personnel : 0601020304
Entrez votre adresse personnelle (format : rue;code postal;ville;pays) : rue de la plage; 10900; Mesnil Saint Père; France
Entrez le lieu de travail : LA PAILLOTTE
Entrez votre numéro de bureau : 2
Entrez le chemin où sauvegarder la fiche contact (ex : ./contact.vcf) : ./contact.vcf
La fiche contact a été générée avec succès.
```

---

### 4. **Simulation d'Examens**

- Choisissez "Simuler la passation d’un examen" en indiquant `4`.
- Chargez un fichier GIFT en indiquant son chemin.
- Répondez aux questions.

```
--- Menu Principal ---
1. Rechercher une question
2. Créer un examen
3. S'identifier
4. Simuler la passation d'un examen
5. Comparer le profil d'un examen
6. Dresser le profil d'un examen
7. Quitter

Choisissez une option : 4

Entrez le chemin du fichier d'examen à passer (./examens/nomFichier.gift) : ./examens/exam1.gift

--- Passation de l'examen ---
Veuillez répondre aux questions suivantes par le numéro quand il est indiqué:

Question 1
Combien font 7 multiplié par 6 ?

Votre réponse : 42
✅ Bonne réponse !

Question 2: La Terre est-elle ronde ?

Veuillez choisir la bonne réponse :
1. TRUE
2. FALSE

Votre réponse : True
❌ Mauvaise réponse. La bonne réponse était : TRUE
```

- Consultez le bilan à la fin de la simulation.

_Par exemple_
```
--- Bilan des réponses ---
Bonnes réponses : 9
Mauvaises réponses : 6
Score obtenu : 60.00%
```

---

### 5. **Comparaison de Profils d’Examens**

- Utilisez "Comparer le profil d’un examen" en choisissant l'option `5`.
- Sélectionnez jusqu’à 3 fichiers de référence pour comparer les types de questions.
- Visualisez un rapport et un graphique d’analyse.

```
Choisissez une option : 5

--- Comparer le profil d'un examen ---
1. exam1
2. exam2
3. examen

Choisissez un examen à comparer (numéro) : 2

Examen sélectionné : exam2
Entrez les chemins des fichiers GIFT de référence (séparés par des virgules) : examens/exam1.gift

--- Rapport de comparaison ---
L'examen sélectionné contient 4 choix multiples de moins que la référence.
L'examen sélectionné contient 3 vrai faux de plus que la référence.
L'examen sélectionné contient 1 correspondance de plus que la référence.
Nombre de questions mot manquant identique.
Nombre de questions numerique identique.
Nombre de questions question ouverte identique.
```

---

### 6. **Dresser le Profil d'un Examen**

- Pour savoir la répartition des questions dans un examen (vrai/faux, correspondances...), indiquez le n°`6` sur le logiciel.
- Entrez le chemin de l'examen pour lequel vous voulez connaitre le profil.
- Observez le résultat.

_Exemple d'utilisation avec le fichier `./examens/exam2.gift`_ 
<img width="1010" alt="Capture d’écran 2024-12-26 à 18 54 11" src="https://github.com/user-attachments/assets/c6e7806f-8213-4a73-bd06-46a57d0a185a" />

---

**Session :** GL02 Automne 2024 - Hackers
