# Installation

Ce dépôt contient deux composantes principales :
- le programme principal (contrôle de la machine, interface utilisateur)
- l’interface opérateur

## Installation du programme principal

## Installation de l'interface opérateur 
Cette section explique chaque étape pour installer facilement l'interface opérateur de la machine à toutous. 

### Prérequis
- Python 3.11 ou une version plus récente
- Windows 10 ou Windows 11 recommandé
- Un appareil compatible série (ex. Arduino) afin de pouvoir communiquer en temps réel avec la machine à toutous.
- Le fichier image `logo.png` dans le même dossier que le fichier de code

### Cloner le dépôt
Afin de copier les fichiers sur votre ordinateur, copier cette commande dans le terminal (VScode ou invite de commande)
** valider quoi mettre ici lorsque le code sera au bon endroit sur github **


# Utilisation
Maintenant que le code est installé sur votre ordinateur, suivez les sections suivantes pour être en mesure d'utiliser adéquatement l'interface et la machine à toutous.

## Utilisation du programme principal

## Utilisation de l'interface opérateur
Une fois l'interface lancée, vous pouvez naviguer, grâce aux boutons de naviguation dans le haut de l'interface, entre les trois pages suivantes:
- La page d'accueil
- La page de personnalisation
- La page de débogage

### Page d'accueil
Cette page permet de déclencher les actions principales de la machine à toutous.

#### Fonctionnalités
- **STOP** : Arrêt d’urgence du système
- **RÉINITIALISER** : Ramène le système à l'état INITIALISER
- **INIT** : Ramène le système à sa position HOME 

#### Informations affichées
- État actuel de la machine
- Port de communication utilisé
- Niveau de difficulté actif du jeu

### Page de personnalisation
Cette page permet de modifier les différents paramètres de jeu.

#### Paramètres ajustables 
Le jeu comporte trois niveaux de difficultés :
- Facile
- Moyen
- Expert

Pour chaque niveau de difficulté, 3 paramètres peuvent être modifiés : 
- **Temps** de jeu
- **Force** de la pince
- **Vitesse** de déplacement du système XY

Vous pouvez ajuster la valeur de chacun des paramètres sur l'interface pour un niveau de difficulté donné. Les valeurs sont automatiquement enregistrées et communiquées au code principal. 

#### Éclairage 
Il est possible de choisir la couleur de l'éclairage intérieur de la machine parmi huit options. 

#### Sécurité
Un bouton **STOP**, qui déclenche l'arrêt d'urgence, est présent sur cette page. 

### Page débogage
Cette page permet de connaître une variété d'information techniques sur le système et en permet le contrôle avancé.

#### Informations affichées 
- État actuel de la machine
- État des boutons de jeu
- Positions actuelles de la pince, du système XY et de l'axe Z
- Les positions d'initialisation du système (position de la pince ouverte et fermée, valeurs maximales en x et y, valeurs maximales de l'axe Z en haut et en bas)

#### Fonctionnalités
- Activation du **mode manuel** pour la pince, le système XY et l'axe Z
- **Changement des positions d'initialisation** pour les trois parties du système
- **STOP** : Arrêt d’urgence du système

### Communication avec la machine à toutous
L’interface communique avec le système embarqué via le port série. Les informations reçues mettent automatiquement l'interface à jour. Il est à noter que l'interface ne peut envoyer de l'information au système principal lorsque celui-ci est dans l'état ACCUEIL ou CHOIX DE DIFFICULTÉ.

