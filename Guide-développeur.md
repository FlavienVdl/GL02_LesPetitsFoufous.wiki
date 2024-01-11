# Objectif de ce guide
Cette page du Wiki est destinée à guider les futurs collaborateurs de ce projet. Il décrira dans un premier temps l'organisation globale du projet et les différents fichiers qui la compose, puis dans un second temps il énoncera différentes pistes d'évolution du projet à moyen terme. 

# Organisation du programme
## Le modèle
### Localisation
Les fichiers définissants le modèle sont situés dans le répertoire *utils*. Ils sont appelés dans le parser pour construire des objets à partir des données brutes.

### Creneau
Le type-objet Creneau est celui au centre du programme.
Il contient 6 attributs :
- ue
- type
- indexSousGroupe
- horaire
- salle
- nbPlaces 

Une méthode **estEnConflit** est définie et permet de déterminer si deux créneaux se chevauchent.

### EnsembleCreneau

Ce type-objet contient un ensemble, ce qui permet de avoir de créneaux doublons.
Il permet de réaliser différentes opérations sur un ensemble de créneaux : 
- addCreneau : Ajoute un créneau si il en conflit avec aucun autre créneau de l'ensemble
- hasCreneau : Dis si un créneau est présent dans l'ensemble
- cardCreneaux : Renvoie le nombre de créneaux de l'ensemble
- unionCreneaux : Renvoie l'union de deux ensembles de créneaux
- interCreneaux : Renvoie les créneaux communs à deux ensembles
- getCreneauxUE : Récupère les créneaux concernant une UE spécifique
- getCreneaux : Renvoie les créneaux de l'ensemble

## Le parser
Situé dans *utils*, ce fichier permet de transformer le contenu d'un fichier .cru en ensemble de créneau. Il est appelé au début de l'exécution de chaque commande manipulant des données CRU.

## Le point d'entrée du programme : index.js
Ce fichier présent est le point d'entrée de la plupart des projets web. 
Il défini les différentes commandes que l'on peut appeler. La plupart des commandes appellent le parser pour construire les données mises en paramètre de la commande. Elles appellent ensuite chacune leur méthode respective, qui est définie dans d'autres fichiers. Certaines méthodes renvoient des chaines particulières, pouvant la gestion et l'affichage de messages d'erreur.

## Les fichiers "commande"
### Localisation et utilisation
Situés dans le dossier *commands* et importés au début de l'index, ces fichiers contiennent les méthodes spécifiques à leur commande associée. 

### Méthodes
Dans chacun de ces fichiers une méthode principale est définie et est appelée dans l'index. Elle s'occupe alors du traitement de données en factorisant les tâches par sous-méthodes. La méthode principale peut réaliser de nombreuses actions comme renvoyer la chaîne qui sera affichée, générer un fichier ou encore interagir de manière persistante avec les données mises en paramètre.

# Pistes d'évolution à moyen terme
## Amélioration de l'interface utilisateur
- Passage de CLI à GUI (ajout d'une interface graphique)
- Ajout de visualisations interactives.
## API REST
- Centralisation des données au sein d'un API.
- Possibilité d'envoyer des requêtes vers cette API.
## Extension des fonctionnalités
- Couverture d'un maximum de fonctionnalités.
## Tests unitaires
- Ajout de tests unitaires automatisés (Jasmine par exemple)
- Intégration continue pour assurer la stabilité du code