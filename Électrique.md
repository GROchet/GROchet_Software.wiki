# Liste de Matériel
|Qté|Item|Source|
|----|--------|--------|
|5|Boutons d'arcade avec DELs| [Ebay](https://www.ebay.com/itm/389823903480?_skw=arcade+buttons&itmmeta=01KP6SQAQ2ZYHK95GNB44GBB3J&hash=item5ac350b6f8:g:EsYAAeSwZJxpyx3i&itmprp=enc%3AAQALAAAA8LB2JXbe%2Bh2pdWBqbR2c2DvzTiy6R9UI4sHW709maGmgD7%2FfHmoUN1Hx2HTChNmt7Xe9Xx5TviB2U%2BkL69lwLushxtLTRT6%2F8AZM1An0Uu9QY56Pb9Ihq3mc2Lntl6B%2FkUrfQsFHA%2Fst7OKv97e4adpKiK659JgIbkCQu2FBPU7T%2FJD4VjeaUMPzr9y8vAJUprmx%2FpzKf%2FfFANzu9d%2FC%2FopkwYyrZfGUy9BuAQdy8zyJIC3HKII%2B3hp6LsvXjdGeEbiKzPZSVVNzlyeedyvpRHbxsMZ1Qpcl6d2vKK4DaUYOtHMmCqtGn32xHDwXVtW3cg%3D%3D%7Ctkp%3ABFBM5qvd2bFn) |
|2|Moteurs Pas-à-pas NEMA 17| [Moteurs provenant d'une imprimante à papier](https://www.casa.co.nz/motors/stepper/KH42JM2B-036-JapanServo-Data_2p.pdf) |
|1| Moteur Pas-à-pas PM42S-048-HHC8 | [Digikey](https://www.digikey.ca/en/products/detail/nmb-technologies-corporation/PM42S-048-HHC8/2417066) |
|2|Interrupteurs de fin de course| [Omron V-156-1C25](https://www.lcsc.com/product-detail/C397115.html?s_z=n_V-156-1C25) |
|11| Sections de 20 DELs indivicuellement addressables | [Amazon](https://www.amazon.ca/16-4FT-WS2812B-Individual-Addressable-5050SMD/dp/B0CFTP3S41?content-id=amzn1.sym.4ac64ff3-cb15-462c-b0b0-88dc4952ed04%3Aamzn1.sym.4ac64ff3-cb15-462c-b0b0-88dc4952ed04&crid=1BSXV31ONX80R&cv_ct_cx=argb%2Bled%2Bstrip&keywords=argb%2Bled%2Bstrip&pd_rd_i=B0CFTP3S41&pd_rd_r=4d9b8c9b-99cb-46b6-b38b-9d5942e5e03e&pd_rd_w=FO1cS&pd_rd_wg=UvIIA&pf_rd_p=4ac64ff3-cb15-462c-b0b0-88dc4952ed04&pf_rd_r=ZZ9RE1BXNC9E1X4TN28D&qid=1776198078&sbo=RZvfv%2F%2FHxDF%2BO5021pAnSA%3D%3D&sprefix=argb%2B%2Caps%2C266&sr=1-4-acb80629-ce74-4cc5-9423-11e8801573fb-spons&aref=a82W7BcnSx&sp_csd=d2lkZ2V0TmFtZT1zcF9zZWFyY2hfdGhlbWF0aWM&th=1) |
|2| Écrans DELs indivicuellement addressables | [LED_Fabric](https://github.com/RacoonDOEggs/LED_Fabric) |
|1| Arduino MEGA| [Arduino Store](https://store-usa.arduino.cc/products/arduino-mega-2560-rev3) |
|1| PCB GROchet|[Repo GROchet_PCB](https://github.com/GROchet/GROchet_PCB)|
|1| Sonar | [HC-SR04](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) |
|| Fils 22 AWG ||

# Schéma Bloc (!Pas à jour!)
![Schema Bloc](https://github.com/GROchet/GROchet_PCB/blob/34b3226413ce8f075bcdded659b912e84b4a39c3/GROchet_Bloc_Diagram.drawio.png)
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
- [BOM Intéractif](https://rawcdn.githack.com/GROchet/GROchet_PCB/34b3226413ce8f075bcdded659b912e84b4a39c3/bom/ibom.html)
- [Fichiers de production (GitHub)](https://github.com/GROchet/GROchet_PCB/blob/34b3226413ce8f075bcdded659b912e84b4a39c3/production/GROchet_PCB.zip)
- [Fichiers de production (Download)](https://github.com/GROchet/GROchet_PCB/raw/refs/heads/master/production/GROchet_PCB.zip)