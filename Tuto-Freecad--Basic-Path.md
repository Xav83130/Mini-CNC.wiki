# Utilisation basic du module "Path" de Freecad V0.17

Ce tutorial vous guideras pour débuter avec l'utilisation du module "Path".

****************!! ATTENTION !!**************** ce module est en construction, il peut contenir des bugs, je vous conseil de bien contrôler vos parcours d'outils avant l'utilisation sur votre machine CNC.

Pour reproduire ce tutoriel, je vous propose de télécharger la pièce avec laquelle j'ai fait le tutoriel. Piece initial à télécharger sans les parcours d'outil [ici](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/Tuto_basic_Path_1.FCStd) 

![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/piece_etape_1.jpeg)
***
1. Une fois le fichier télécharger et ouvert, allez dans l'atelier "Path"
![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/1-atelier_path.jpeg)
***
2. Nous allons utiliser les outils entourés en couleurs
![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/barre_outils.jpg)
     * ****************Rouge**************** : Créer un object trajectoire de travail
     * ****************Orange**************** : Post-traitement de la tache sélectionnée.
     * ****************Vert**************** : Magasin d'outils.
     * ****************Bleu**************** : Parcours par rapport à un bords.
     * ****************Jaune**************** : Création d'une poche.
***
3. Cliquer sur l'icône "Créer un object trajectoire de travail" en rouge.
![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/barre_outils.jpg)
* Un pop-up s'ouvre, cliquer sur "****************OK****************".
* Dans la fenêtre de "vue combinée", "****************Job****************" est créé ainsi que "****************default_Tool****************".

![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/Vue_combinee_Job1.jpeg)
***
4. Double-cliquer sur "**Job**". CNC Job s'ouvre dans la vue combinée. 
     On vois 3 onglets : 
* **General**
* **Stock**
* **Post Processing**

Aller sur l'Onglet "**Post Processing**".
* Sélectionner le post-processeur que vous désirez utiliser (dans mon cas, GRBL).
* Une fois sélectionner cliquer sur "**OK**".

![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/doubleclic_Job_post_processing.jpeg)
***
5. Double-cliquer sur "**Default_Tool**"
* Tool Control s'ouvre dans la vue combinée.

Cliquer sur "**Edit Local Copy...**" (un pop-up s'ouvre).
* Pour l'exemple nous allons juste modifier le Diamètre de l'outil 3mm.
* Ensuite entrer les vitesses de déplacement de l'outil et la vitesse de la broche.
* Cliquer sur "**OK**".

![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/Tool_control.jpeg)
***
A partir de maintenant nous allons créer les parcours d'outil.

Pour faire simple, je vais utiliser l'outil par défaut "**Default_Tool**", je reviendrais sur le magasin d'outil en fin de tutoriel.
***
6. Cliquer sur l'icône "Parcours par rapport à un bords" en Bleu.
![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/barre_outils.jpg)
     
Aller sur l'onglet "**Base Geometry**".
* Sélectionner les arêtes du carré traversant (en vert sur l'image ci-dessous).
![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/carre_selection.jpeg)
* Cliquer sur "**Add**". Les arêtes sont ajoutées.
     
Aller ensuite dans l'onglet "**Depths**". 
* **Final Depth** est à -10mm (correspond à l'épaisseur à usiner)
* **Step down** correspond à la profondeur de passe 1mm dans notre cas.
     
Aller dans l'onglet "**Operation**".
* **Tool Controller** (notre outil) : Default_Tool.
* **Cut Side** : Inside (pour effectuer un détourage intérieur).
* **Direction** : CW (direction de l'usinage).
* **Extra Offset** : 0,00mm (ajoute un offset au diamètre de l'outil).

Cliquer sur "**Apply**" (Applique les changements). le parcours de détourage intérieur apparait.
     
![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/carre_detourage_inter.jpeg)

7. Cliquer sur l'icône "**Création d'une poche**" en Jaune.
![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/barre_outils.jpg)
     Dans la vue combinée plusieurs onglets apparaissent: 
* **Base Geometry**
* **Depths**
* **Heights**
* **Operation**

Aller dans "**Base Geometry**" 
* Sélectionner le fond de la poche.
* Cliquer sur "**Add**". La face est ajoutée.

![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/onglet_operation.jpeg)

Cliquer sur "**Apply**" (Applique le changement). le parcours de poche apparait.

8. Détourage extérieur
* Sélectionner 2 arêtes (flèches Jaune)
* Cliquer sur l'icône (flèche Rouge)
* En cliquant sur cette icône, le reste des arêtes sont sélectionnées automatiquement. 

![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/detourage_ext__selection.jpeg)

9. Répéter maintenant **l'étape 6** (détourage intérieur)
Aller dans l'onglet "**Operation**".
* **Tool Controller** (notre outil) : Default_Tool.
* **Cut Side** : Outside (pour effectuer un détourage extérieur).
* **Direction** : CW (direction de l'usinage).
* **Extra Offset** : 0,00mm (ajoute un offset au diamètre de l'outil).

Cliquer sur "**Apply**" (Applique les changements). le parcours de détourage extérieur apparait.

![](https://github.com/Xav83130/Mini-CNC/blob/master/Tuto_Freecad/images/detourage_ext__parcours.jpeg)

10. Enregistrer le Gcode.

* Sélectionner "**Job**" dans la vue combinée.
* Cliquer sur l'icône Orange de la barre d'outil.
* Sauvegarder le fichier au format accepté par votre logiciel de commande de votre machine. (.nc, .ngc, ...)
* Le Gcode s'affiche dans un pop-up. Cliquer sur "**OK**".

## Astuce:

1. **changer l'ordre des parcours**
* Pour changer l'ordre d'usinage, il suffit de double cliquer sur "**Job**".
* Faire glisser l'operation que vous voulez déplacer et cliquer sur "**OK**".

## !!Bravo!! vous avez réussi à créer votre 1er Gcode avec Freecad.

Je vous incites a faire des essais, changer des paramètres et si vous trouvez des bugs, les poster sur le Forum Officiel [Forum Path/CAM](https://forum.freecadweb.org/viewforum.php?style=4&f=15) 