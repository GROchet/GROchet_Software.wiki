# Installation

Ce dépôt contient deux composantes principales :
- le programme principal (contrôle de la machine, interface utilisateur)
- l’interface opérateur

## Installation du programme principal

- Cloner le dépôt
Afin de copier les fichiers sur votre ordinateur, copier cette commande dans le terminal (VScode ou invite de commande)
```
git clone --recurse-submodules git@github.com:GROchet/GROchet_Software.git
cd GROchet_Software
git submodule update --init --remote
```

- Ouvrir le projet ```GROchet_firmware``` dans VsCode avec l'extension [PlatformIO](https://platformio.org/).
- Brancher le câble USB au Arduino MEGA.
- Compiler et télécharger le code grâce à la flèche vers la droite au bas de l'écran.

## Installation de l'interface opérateur 
Cette section explique chaque étape pour installer facilement l'interface opérateur de la machine à toutous. 

### Prérequis
- Windows 10 ou Windows 11 recommandé
- [Python 3.11 ou une version plus récente](https://www.python.org/downloads/)
- [Git](https://git-scm.com/)
- Un appareil compatible série (ex. Arduino) afin de pouvoir communiquer en temps réel avec la machine à toutous.
- Le fichier image `logo.png` dans le même dossier que le fichier de code

### Cloner le dépôt
Afin de copier les fichiers sur votre ordinateur, copier cette commande dans le terminal (VScode ou invite de commande)
```
git clone --recurse-submodules git@github.com:GROchet/GROchet_Software.git
cd GROchet_Software
git submodule update --init --remote
```

### Démarrer l'application
Naviguez dans ```GROchet_Software\GROchet_interface_operateur\interface_operateur``` puis démarrez ```setup_venv.bat``` en double cliquant dessus.

Il est normal que la console n'affiche rien pendant plusieurs secondes pendant la première installation. Soyez patient.

# Utilisation
Maintenant que le code est installé sur votre ordinateur, suivez les sections suivantes pour être en mesure d'utiliser adéquatement l'interface et la machine à toutous.

## [Documentation du code Arduino](https://grochet.github.io/GROchet_Software/)
La documentation du code principal (classes, fonctions, etc.) générée automatiquement dans doxygen (à l'aide de Claude) est disponible sur le lien du titre de cette section. 


## Utilisation du programme principal

## Utilisation de l'interface opérateur
Une fois l'interface lancée, vous pouvez naviguer, grâce aux boutons de naviguation dans le haut de l'interface, entre les trois pages suivantes:
- La page d'accueil
- La page de personnalisation
- La page de débogage

### Page d'accueil
Cette page permet de déclencher les actions principales de la machine à toutous.
<img width="753" height="388" alt="image" src="https://github.com/user-attachments/assets/52d79c0e-6491-494c-9481-4f34502c370b" />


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
<img width="746" height="382" alt="image" src="https://github.com/user-attachments/assets/0e1c9c59-e985-4e7a-85a2-07e6ed34a8a7" />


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
<img width="808" height="412" alt="image" src="https://github.com/user-attachments/assets/c30fee14-a223-4e42-beb2-4d0e8c66c8ca" />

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

