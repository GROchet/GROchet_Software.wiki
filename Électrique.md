# Schéma Bloc
![Schema Bloc](https://github.com/GROchet/GROchet_PCB/blob/master/GROchet_Bloc_Diagram.drawio.png)
# Plans Élecriques
- [Plan de branchements](https://github.com/GROchet/GROchet_Software/blob/428005520580954c840254a7b80063c5820991ab/Documentation/Electrique/GROchet_Wiring_Diagram.pdf) 
- [Schéma PCB GROchet](https://github.com/GROchet/GROchet_PCB/blob/34b3226413ce8f075bcdded659b912e84b4a39c3/GROchet_Schematic.pdf)

# Documentation PCB GROchet
## Apperçu
![topview](https://github.com/GROchet/GROchet_PCB/blob/34b3226413ce8f075bcdded659b912e84b4a39c3/TopView.png)
![modules](https://github.com/GROchet/GROchet_PCB/blob/34b3226413ce8f075bcdded659b912e84b4a39c3/TopViewAnotated.png)

## Problèmes Connus
- Empreinte de Q1 et Q2 incorrecte
- Manque un connecteur pour le sonar
- Si le PCB n'est pas alimenté par la source 12V et que le port USB du Arduino MEGA est branché, le convertisseur Buck permet le passage de courant. Solution Suggérée: Ajouter un circuit de protection de polarité inverse entre le 5V du convertisseur Buck et l'alimentation 5V du Arduino MEGA.
- Le dessous des broches de J7 crée un court-circuit sur le métal du connecteur USB du Arduino MEGA lorsque le PCB est assemblé sur celui-ci.

## Matériel
**Il se peut qu'une page de sécurité s'ouvre lorsque vous cliquez sur le lien. Vous pouvez appuyer sur <img src="https://github.com/GROchet/GROchet_Software/blob/6ee73150fb4eb9ba99e7f02cd565c7441d13cdf0/Documentation/Electrique/Images/OpenThePage.png" alt="Open the page" width="60" height="20"> pour continuer.**
- [BOM Interactif](https://rawcdn.githack.com/GROchet/GROchet_PCB/34b3226413ce8f075bcdded659b912e84b4a39c3/bom/ibom.html)
- [Fichiers de production (GitHub)](https://github.com/GROchet/GROchet_PCB/blob/34b3226413ce8f075bcdded659b912e84b4a39c3/production/GROchet_PCB.zip)
- [Fichiers de production (Download)](https://github.com/GROchet/GROchet_PCB/raw/refs/heads/master/production/GROchet_PCB.zip)