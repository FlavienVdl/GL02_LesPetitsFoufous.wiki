# Guide de Démarrage Utilisateur - Outil de Suivi d'Occupation des Salles de Cours

Bienvenue dans l'outil de suivi d'occupation des salles de cours développé par l'Université de la République de Sealand. Cet outil a été conçu pour faciliter la gestion des locaux et l'organisation des étudiants et des enseignants en mettant à disposition un moyen numérique commun de suivi d'occupation des salles de cours.

## Installation

Pour commencer, suivez ces étapes d'installation :

1. Assurez-vous d'avoir [Node.js](https://nodejs.org/) installé sur votre machine.
2. Ouvrez un terminal et exécutez la commande suivante pour installer les dépendances nécessaires :

```bash
npm install
```

## Fonctionnalités

L'outil offre plusieurs fonctionnalités pour vous aider à gérer l'occupation des salles de cours. Voici un aperçu des principales commandes disponibles :

1. **Afficher les commandes disponibles :**

```bash
node . -help
```

2. **Afficher l'aide pour une commande spécifique :**

```bash
node . <commande> -help
```

### Fonctionnalité n°1 : Trouver les salles associées à un cours

Pour obtenir les salles associées à un cours donné, utilisez la commande suivante :

```bash
node . find-salles <chemin> <cours>
```

- `<chemin>` : Chemin du fichier ou du dossier contenant les créneaux.
- `<cours>` : Le cours à rechercher.

### Fonctionnalité n°2 : Récupérer les capacités maximales d'une salle

Pour obtenir les capacités maximales en termes de nombre de places d'une salle donnée, utilisez la commande suivante :

```bash
node . capacite-max <chemin> <salle>
```

- `<chemin>` : Chemin du fichier ou du dossier contenant les créneaux.
- `<salle>` : La salle à rechercher.

... et ainsi de suite pour les autres fonctionnalités. Consultez l'aide pour chaque commande pour plus de détails.

## Test

Pour tester l'outil, des jeux de données sont disponibles dans le dossier `exemple_data`. Par exemple, pour vérifier la qualité des données d'emploi du temps, utilisez la commande suivante :

```bash
node . verify-emploidutemps ./exemple_data/small_exemple.cru
```

## Liste des Contributeurs

- **Professeur** : Matthieu TIXIER
- **Équipe Les Petits Foufous** : Ali MIKOU, Eyvan FAURE, Alexis MARECHAL, Louis HALLEY
- **Équipe Les Sealanders** : Flavien VIDAL, Olivier BESNARD, Aurele CHAMBON, Tifenn NOËL, Adrien TORRENT

N'hésitez pas à explorer les différentes fonctionnalités de l'outil et à ajuster les commandes en fonction de vos besoins. Bonne utilisation !