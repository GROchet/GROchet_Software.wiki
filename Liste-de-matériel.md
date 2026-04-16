## Matériel nécessaire

Les prochaines sections présentent le matériel nécessaire pour construire le GROchet (traduit en français). Les composantes mécaniques, à imprimer en 3D, ainsi que plusieurs composantes électroniques (excepté les fils et les composantes du PCB) se retrouvent dans le BOM généré directement à partir du Onshape de l'équipe. En cas de disparité entre les listes ci-dessous et le Onshape, le Onshape prévaut. Les noms des pièces de quincaillerie ont été traduits sur cette page, mais ont leur nom original en anglais dans le BOM du Onshape

BOM tiré du Onshape:
[BOM of ASMBLY - Machine toutou.csv.xlsx](https://github.com/user-attachments/files/26318343/BOM.of.ASMBLY.-.Machine.toutou.csv.xlsx)



## Pièces à imprimer
Les pièces suivantes doivent être imprimées en PLA.
**Paramètres de l'impression 3D à écrire!!!**
**Manque poulies et pince**
|Nom de la pièce |Quantité |
| -------- | ------- |
|Connecteur dessus dessous | 2|
|Spacer côté | 10|
|Spacer avant | 3|
|Spacer arrière| 5|
|Spacer connect avant| 2|
|Penture 1| 2|
|Penture 2| 2|
|Charriot X haut| 1|
|Charriot X bas| 1|
|Support interrupteur 1 |1|
|Support interrupteur 2| 1|
|Support moteur| 4|
|Rail Y| 2|
|Support chaîne porte-cable| 1|
|Poulie passive| 6|
|Poulie passive gauche| 1|
|Poulie passive droite| 1|
|Poulie axe Z| 1|
|Roue guidage| 4|
|Fixation pivot|3|
|Crochet|3|
|Guide linéaire|1|
|Couvercle boitier|1|
|Boitier droit|1|
|Boitier gauche|1|
|Dessus boitier|1|
|Boitier bas gauche|1|
|Boitier bas droit|1|
|Support éloigner chaîne|1|
|Insert pour vis M3| Min 20|


Il est possible de fusionner les plaques de bois de la structure extérieure si la découpeuse laser (ou autre méthode de coupe) permet d'utiliser des planches de bois de plus grande dimension. 

### Composantes électroniques
Les schémas des composantes faites sur mesure sont disponibles dans le dossier électronique du dépôt. Voir également ce dossier pour la source de toutes les composantes.
|Quantité|Pièce|Lien ou remarque |
| -------- | ------- | ------- |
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
| Moteur pas à pas Nema 17 BF42HS40-1704-13A| 2||
| Moteur pas à pas PM Bipolaire 24V PM42S-048-HHC8| 2|https://www.digikey.ca/en/products/detail/nmb-technologies-corporation/PM42S-048-HHC8/2417066?gclsrc=aw.ds&gad_source=1&gad_campaignid=23158240004&gbraid=0AAAAADrbLlhED_tdNsta8ch2SrMnusl10&gclid=CjwKCAjwnN3OBhA8EiwAfpTYemRx5TWB7rcTznjNiLE63JoOvtOFrrR6m2JlLTs7GqyezTh6qQY2thoCGiYQAvD_BwE|
| Interrupteur de fin de course Omron Electronics V-15G2-1C5-K| 2| https://www.digikey.com/en/products/detail/omron-electronics-inc-emc-div/V-15G2-1C5-K/1829053|
| Boutons d'arcade avec interrupteur (préciser)| 5||
| Matrice de DELs| 2| Sur mesure|
| Bandes de DELs| 7| Sur mesure|
| Arduino Mega| 1||
| PCB monté| 1|Sur mesure, voir documentation|
| Fils| ||
| Connecteurs| ||

### Composantes mécaniques
|Pièce |Quantité |Lien ou remarque |
| -------- | ------- | ------- |
| Planches de bois 18x32, 3/16"| 14||
| Plexiglass (0,5 m^2 ou plus, voir CAO)| 1||
| Canal en U en aluminium 24" #585466 (31t)| 4| https://www.servocity.com/24-0-aluminum-channel/|
| Canal en U en aluminium 15" #585458 (19t)| 2| https://www.servocity.com/15-00-aluminum-channel/|
| Canal en U en aluminium 18" #585462 (23t)| 2| https://www.servocity.com/18-00-aluminum-channel/|
| Connecteur plat à 90°| 11|https://www.servocity.com/90-flat-pattern-bracket-a/|
| Entretoise ronde filetée en aluminium 1/4" OD (Fillet 6-32) - Longueur 1.32"| 14|https://www.servocity.com/1-32-length-1-4-od-round-aluminum-standoff-6-32-thread/|
| Coupleur d'arbre avec vis de serrage de 0.250" à 0.250" 625104| 2|https://www.servocity.com/639016-assortment-pack/|
| Ensemble de rail de guidage linéaire 400 mm OD8 mm (avec au moins 4 vis de serrage, 2 roulements à billes, 4 supports d'arbre ainsi qu'une tige linéaire pouvant être utilisée comme vis sans fin dans la pince)| 1| https://www.amazon.ca/-/fr/Ensemble-lin%C3%A9aire-SBRRAIL-mouvement-automatis%C3%A9es/dp/B0BJV8SFMR/|
| Extrusion 15 mm - 420mm - Terminaison 90° REV-41-1432| 2|https://www.revrobotics.com/15mm-extrusions/ |
| Arbre de 8 mm de diamètre| 2||
| Roulement à billes à bride 1/4" x 1/2" 535198| 2| https://www.servocity.com/1-4-id-x-1-2-od-flanged-ball-bearing-2-pack/|
|Rondelle structurale en acier trempé #6 acier inoxydable|12||
|Rondelle structurale en acier trempé 1/4 acier inoxydable   |8||
|Rondelle élastique cônique M4 acier inoxydable    |2||
|Vis à tête cylindrique à six pans creux #4-40 x 0.375 acier inoxydable   |2||
|Vis à tête cylindrique à six pans creux #6-32 x 0.375 acier inoxydable |35||
|Vis à tête cylindrique creuse #6-32 x 1.25 acier inoxydable  |72||
|Vis à tête hexagonale creuse M2x0.40 x 6 acier inoxydable |1||
|Vis à tête hexagonale creuse M2x0.40 x 10 acier inoxydable |4||
|Vis à tête hexagonale creuse M2x0.40 x 12 acier inoxydable |3||
|Vis à tête hexagonale creuse M2.5x0.45 x 5 acier inoxydable  |4||
|Vis à tête hexagonale creuse M2.5x0.45 x 12 acier inoxydable  |4||
|Vis à tête hexagonale creuse M3x0.50 x 5 acier inoxydable  |4||
|Vis à tête hexagonale creuse M3x0.50 x 10 acier|3||
|Vis à tête hexagonale creuse M3x0.50 x 10 acier inoxydable |5||
|Vis à tête hexagonale creuse M3x0.50 x 12 acier inoxydable  |25||
|Vis à tête hexagonale creuse M3x0.50 x 16 acier inoxydable  |24||
|Vis à tête hexagonale creuse M4x0.70 x 10 acier inoxydable  |2||
|Vis à tête hexagonale creuse M4x0.70 x 14 acier inoxydable |8||
|Écrou hexagonal mince grade A & B M2 acier inoxydable |4||
|Écrou hexagonal mince grade A & B M3 acier inoxydable  |44||
|Écrou hexagonal grade A & B M3x0.5 Nylon   |9||
|Écrou hexagonal grade A & B M2.5x0.45 Nylon   3|||
|Écrou hexagonal #6-32 acier inoxydable |74||
|Écrou en cuivre, lead de 8 mm |1||

