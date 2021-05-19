# Limites

  * Nous avions prévus de "legonizer" toute la ville. Malheureusement nous avons sous-estimés le temps d’exécution du lancés de rayons. Donc nous devions l’exécuter sur des petits fichiers .GML. Notre modèle qui permettait de seulement contenir l'information de la case la plus haute pour ne pas surcharger la ram n'avait donc plus trop de sens. 

  * Son avantage est qu'il est très léger, et que le nombre de hauteur et les cases vides n'influent pas sur la capacité de mémoire utilisés. Le principe avaient été basé sur le modèle du [projet](https://github.com/VCityTeam/DatAgora/tree/master/Lego-city-counter) déjà existant sur Unity. Si nous devions refaire le projet, je réaliserai une structure un peu différente afin de pouvoir vraiment travailler sur l'optimisation des legos avec une structure de données adapté. Si j'avais eu plus de temps, j'aurai réalisé un nouveaux module en parallèle de Voxelizer.

# Recherche : Proposition d'une nouvelle structure de données

  * Une liste ou un tableau avec la dimension (mapsize.x * mapsize.y * horizontalStep) d'un objet Cube. Elle serait donc en 3 dimensions !

  * Un lego serait une classe qui contient une liste de cubes dans un axe donnée.
  
  * code d'initialisation de la structure de données : 

  Avec ce système on aurait que les cubes qui ont des faces extérieurs visibles et cela nous permettrait d'avoir les intérieurs creux.
  On passerait donc d'un système de 2 dimensions a 3. (Vous pouvez reprendre la fonction de mon maillage de Voxelizer en gridMode 0 pour faire cette fonction.
  ```
  for(int i = 0; i< mapsize.x; i++) {
     for(int j = 0; j < mapsize.y; j++){
        int index = i + j * mapsize.y;
        //cas sur j+1
        if( j < mapsize.y - 1){
            double deltaheight = tileHeight.at(index).height - tileHeight.at(index + 1).height;
            for(int k = 1; k * sizeStep < deltaHeight; k++){
               // On instancie tout les cubes sur la rangés verticale
               cubesList[i][j + 1][ hauteur du cube l'index actuelle + k] = Cube(i, ....)
            }
        } else if(i < mapsize.x - 1) {
          //cas pour la rangée dans l'autre sens
          .....
        }
     } 
  }
  ```
 Une fois qu'on a notre structure de donnée en 3D avec seulement les cubes visibles, on peut travailler dessus étage par étage pour définir des legos.

  Pour print la structure de donnée dans un fichier 3D, on parcours la liste des cubes en 3 dimensions. On peut ainsi facilement faire étage par étage pour établir un mode d'emploi de la construction. Si nous avons définie les legos au préalable, nous pouvons parcourir cette liste qui contient l'ensemble des cubes.

* Architecture 

   <p align="center">
   <img src="https://github.com/VCityTeam/DA-POM-Legonizer/wiki/UMLlegonizer.png" width=80% >
   </p>


