L'assemblage complet est disponible sur le Onshape du projet:   [Onshape](https://cad.onshape.com/documents/48efe4482db78c451e3ebd4f/w/11a3e395f8c4250e780cd897/e/d138a82f60974ec4aa652d37?renderMode=0&uiState=69c43811f78995f07fb88f92)


## Assemblage de la structure de métal
La base du GROchet est constituée des profilés en U en aluminium, reliés par des profilés à 90°. Les vis utilisées sont des 6/32" de longueur 3/8". Il est important de se fier au Onshape pour le positionnement des vis puisque celui-ci impacte grandement la solidité de la structure, et que l'espace est limité à certains endroits de celle-ci. Il faut aussi faire attention au sens des vis, car la structure ne permet pas de tout mettre les têtes de vis à l'extérieur et les boulons à l'intérieur des profilés.

<img width="574" height="513" alt="image" src="https://github.com/user-attachments/assets/296343c8-0aad-48f4-8d3f-fc0d94644669" />
 
## Assemblage du core XY
### Étapes préliminaires:
-Insérer les inserts pour vis M3 dans le plastique du rail X dans les trous pour fixer la courroie. **INSERER IMAGE ???**
-Mettre les roulements à billes à l'intérieur des poulies (2 roulements par poulies) 

<img width="1228" height="725" alt="Capture d’écran 2026-04-16 202735" src="https://github.com/user-attachments/assets/e90d80eb-7d3d-459c-be6e-9970a71a3bad" />

1. Ensemble le chariot en x comme montré dans le cad.
2. Insérer les extrusion dans le chariot en y.
3. Fixer l'extimité de l'extrusion qui n'est pas mobile avec une vis m3 (bien serrer la vise).
4. Faire glisser le chariot x sur les extrusion jusqu'à qu'il touche le chariot en y.
(une deuxième personne est nécessaire pour cette partie de montage)
5. Tirer pour que la seconde extrusion vienne s'accoter sur le chariot en x.
6. Fixer l'extimité de l'extrusion avec une vis m3 (bien serrer la vise).
7. Ajouter 2 boulon m3, un dans la fentes du bas et un dans la fente extérieur, faire pour chaque extrusion.
8. Faire glisser les boulon jusqu'à qu'il s'aligne dans les trous ovales du chariot en y.
9. Viser dans les boulon des vise m3 (dans les trous ovales), utiliser un petit tournevis pour maintenir en place le boulon.
10. Ajouter le deuxième chariot en y à l'extrémité ouverte.
11. Refaire les étape 4, 5, 6, 8 et 9 avec le nouveau charriot en y.
12. Fixer les roulements à bille de guidage avec 8 vis m4, 4 pour chaque extrémité.
13. Glisser le montage dans les rails linéaire.

## Assemblage de la pince
Par soucis d'allégier les étapes, toutes les vis à ajouter nécéssite d'ajouter les écrous aussi (sauf ceux qui ont des inserts). 
1. Mettre des inserts M3 dans les trous prévus à cet effet sur le boitier boitier du dynamixel, sur l'attache de la vis sans fin.
2. Faire un plat sur la vis filetée.
3. Fixer le dynamixel au boitier à l'aide de 4 vis M2.5 x 0.45 x 5 mm.
4. Assembler le boitier avec les vis M3.
5. Fixer l'attache ronde en laiton du dynamixel sur celui-ci. Attacher la vis sans fin au dynamixel avec une vis M3 comme une vis de serrage (set screw) passant par la pièce attache en PLA, puis à l'aide de 2 M1.6 x 0.35 x 12 mm se fixer à l'attache en laiton.
6. Mettre le guide linéaire dans le boitier du bas (*Attention à l'orientation pour pouvoir fixer les crochets*), fermer le boitier à l'aide de vis M3 x 0.5 x 12 mm.
7. Fixer les fixations de pivot, et les crochets.
8. Fixer les crochets sur le guide linéaire avec des vis M2.
 

## Découpe des planches de bois
L'extérieur de la structure extérieure est fait de planches de bois 3/16" découpées par découpe laser. La découpe laser est fortement conseillée puisqu'elle permet plus de précision et est adaptée au design des planches.

Pour bien découper les pièces, il faut exporter chacune des planches de la structure principale en tant que DXF, puis adapter le DXF aux paramètres de la découpeuse laser utilisée. Les DXF sont aussi disponibles dans la section mécanique du repo.

À noter, la chute a un angle de 45 degrés qui n'est pas considéré par la découpe laser. Il faut alors soit sabler le coin pour qu'il rentre bien dans la chute après avoir utilisé la découpe laser, ou découper manuellement à la scie l'angle désiré.

La peinture des pièces peut être faite après leur découpe si désiré. Il est recommandé de la faire avant l'assemblage puisque certains côtés seront difficilement accessibles après.

## Diffuseur et plexiglass
Pour les plexiglass, il faut une plaque de 420 mm x 370 mm et deux plaques de 380 mm x 420 mm. Voir le CAO pour l'emplacement des trous.

Pour diffuser la lumière des DEL, un diffuseur de télévision a été utilisé.

*Notez bien qu'il est possible de remplacer le plexiglass par un autre matériau transparent ou encore ne pas mettre de plexiglass. Le diffuseur peut-être remplacés par une feuille ou aucun diffuseur. Ce sont des choix esthétiques.*

## Assemblage de la coque extérieure
La structure extérieure doit être assemblée dans un ordre précis afin de pouvoir mettre toutes les vis. Il est recommandé d'être au moins deux personnes à assembler puisque certaines vis sont plus difficiles à placer. Puisque plusieurs pièces peuvent sembler symétriques, il est préférable de vérifier que les joints s'emboîtent bien avant de visser pour s'assurer que toutes les pièces sont du bon côté. Lorsqu'il est mentionné de coller une pièce, il faut utiliser de la colle à bois ou de la colle forte pour que les joints restent emboîtés.


<img width="417" height="388" alt="image" src="https://github.com/user-attachments/assets/29589f70-cb12-479b-a3b9-43b83e6bf54f" />

### Étapes préliminaires:
- Coller les morceaux de diffuseur et les DELs sur le panneau avant haut;
- Visser les plexiglass sur les deux planches de bois associées;
- Fixer les boutons, visser les matrices de DELs et coller le diffuseur sur le panneaux des boutons. 

### Assemblage:
- Connecter les deux planches du dessous à l'aide du connecteur imprimé en 3D;
- Placer la structure de métal sur les planches du dessous (s'assurer d'avoir la bonne orientation);
- Mettre en place et coller tous les panneaux de la chute;
- Placer puis visser le panneau avant en utilisant les espaceurs avants pour le connecter à la structure principale (colle optionnelle);
- Placer puis visser un des côtés en utilisant les espaceurs de côtés (colle optionnelle);
- Placer puis visser le panneau arrière en utilisant les espaceurs arrière (colle optionnelle);
- Placer puis visser l'autre panneau de côté en utilisant les espaceurs de côté (colle optionnelle). Il se peut qu'il soit ardu de visser le bas du panneau et qu'il soit nécessaire mettre la machine sur le côté pour plus facilement accéder aux trous et aux espaceurs;
- Connecter les deux planches du dessus à l'aide du connecteur imprimé en 3D, puis les placer sur le dessus (ne pas coller les planches pour garder un accès facile à toutes les composantes électriques et mécaniques).
- Si elle n'a pas été collée, coller le panneau du dessous au reste de la structure.
- Ajouter, puis coller les panneaux constituant la boîte électrique.



