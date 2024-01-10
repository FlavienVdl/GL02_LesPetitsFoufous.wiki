Cette page du Wiki est destinée à guider les futurs collaborateurs de ce projet. Il décrira dans un premier temps l'organisation globale du projet et les différents fichiers qui la compose, puis dans un second temps il énoncera différentes pistes d'évolution du projet à moyen terme. 

# Organisation du programme
## Le modèle
### Localisation
Les fichiers définissants le modèle sont situés dans le répertoire *utils*. Ils sont appelés dans le parser pour construire des objets à partir des données brutes.

### Creneau
Le type-objet Creneau est celui au centre du programme. \n
Il contient 6 attributs :
- ue
- type
- indexSousGroupe
- horaire
- salle
- nbPlaces 

## Le Parser

## Le point d'entrée du programme : index.js
Ce fichier présent est le point d'entrée de la plupart des projets web. 
Il défini les différentes commandes que l'on peut appeler. La plupart des commandes appellent le parser pour construire les données mises en paramètre de la commande. Elles appellent ensuite chacune leur méthode respective, qui est définie dans d'autres fichiers. Certaines méthodes renvoient des chaines particulières, pouvant la gestion et l'affichage de messages d'erreur.

## Les fichiers "commande"
### Localisation et utilisation
Situés dans le dossier *commands* et importés au début de l'index, ces fichiers contiennent les méthodes spécifiques à leur commande associée. 

### Méthodes
Dans chacun de ces fichiers une méthode principale est définie et est appelée dans l'index. Elle s'occupe alors du traitement de données en factorisant les tâches par sous-méthodes. La méthode principale peut réaliser de nombreuses actions comme renvoyer la chaine qui sera affichée, générer un fichier ou encore interagir de manière persistante avec les données mises en paramètre.

## Les dépendances

# Pistes d'évolution à moyen terme