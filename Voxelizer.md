# Voxelizer

  * ## Objectifs
    Le but de ce module est de transformer les données 3D triangulés en un modèle [voxelisé](https://fr.wikipedia.org/wiki/Voxel). Il existe plusieurs paramètres pour que l'utilisateur puisse décider de la taille de la grille. Il reste toutefois simple d'utilisation.</br>

       <p align="center">
       <img src="https://github.com/VCityTeam/DA-POM-Legonizer/wiki/nbrays.png" width=100% >
       </p>

 * ## Exécution
    ```sh
    cd DA-POM-Legonizer/x64/Debug
    ./<executable> [MYFILE.gml] --voxelizer[OPTIONS] 
    ```
    ### Exemples : 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --voxelizer 100 100 50 1 1 ``` 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --voxelizer 100 100 50 1 1 output/result.obj ```
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --voxelizer 100 100 50 1 1 output/result.obj output/heightmap.csv  ```
  

    
  * ## Paramètres
  
    | Options | optionnel | type | par défaut | données membre |
    | --- | --- | --- | --- | --- |
    | Nombre de lancés de rayons de X | non | int | 100 | mapSizeX |
    | Nombre de lancés de rayons de Y | non | int | 100 | mapSizeY |
    | Nombre de découpage en hauteur | non | int | 50 | horizontalStep |
    | Mode de remaillage | non | int | 1 | gridmode|
    | Matériaux différents pour le sol et les bâtiments | non | bool | 1 | material |
    | Nom de fichier en sortie (.obj) | oui | std::string | output/result.obj | outPutFileName
    | Nom de fichier en sortie de la heigtmap (.csv) | oui | std::string | output/heightmap.csv| fileNameCSV


  * ## Debug

    Le module intègre également le paramètre debug, qui permet d'afficher plus de détails lors de son fonctionnement. 

      ### Exemples : 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml -debug --voxelizer 100 100 50 1 1 ``` 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --debug --voxelizer 100 100 50 1 1 output/heightmap.csv ```
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --debug --voxelizer 100 100 50 1 1 output/heightmap.csv output/result.obj ```

  * ## Fonctionnement 

    * ### Principe

      On execute des lancés de rayon de manière quadrillé sur les triangles. A partir de cela nous pouvons avoir une heightmap indiquant le point le plus haut de chaque cube. Nous effectuons un nouveaux maillage a partir de cette heightmap pour enfin la transformer en un fichier .obj de manière voxelisé.
      <p align="center">
      <img src="https://github.com/VCityTeam/DA-POM-Legonizer/wiki/propaint.png" width=80% >
      </p>

    * ### Lien avec triangulation 
        Le module triangulate nous permet de calculer les bornes du modele ```.gml``` pour savoir a partir de quelles positions l'algorithme doit lancer les rayons. L'utilisateur n'a plus qu'a décider combien de rayons il souhaite utiliser sur l'axe X et sur l'axe Y. Enfin la hauteur est aussi calculé, l'utilisateur peut le selectionner le nombres de pas qu'il souhaite sur l'axe vertical

    * ### Agencement des faces (gridMode)

      Les vertex de la face du haut (RectangleFace.top dans notre structure de données) utilisent les vertex de leur précédent voisin dans la colonne ou dans la ligne pour optimiser la taille des données et éviter les doublons.

      Il existe 2 modes de remaillages différents : 
      <p align="center">
         <img src="https://github.com/VCityTeam/DA-POM-Legonizer/wiki/Modes.png" width=80% >
      </p>


      * **mode 0** (voir schéma ci dessous) :
          * On calcule la différence de hauteur entre les faces
          * On la découpe en fonction du nombre de part que l'utilisateur souhaite découper
          <p align="center">
          <img src="https://github.com/VCityTeam/DA-POM-Legonizer/wiki/mode1.png" width=30% >
          </p>

      * **mode 1** 
          * On calcule la différence de hauteur entre les faces
          * On lie une case a une deuxième si elles ont une hauteur différente

          <p align="center">
          <img src="https://github.com/VCityTeam/DA-POM-Legonizer/wiki/mode0.png" width=30% >
          </p>
    * ### UV
      Le maillage est différencié en 2 types de matériaux : 
         * Un matériau pour le sol
         * Un matériau pour les batiments

    * ### Architecture
      Les fichiers ajoutés se sépare en deux catégories principales : 
         * Le Raycast provenant de 3DUSE et adapté pour être intégré dans notre application
         * Notre code qui permet d'établir une nouvelle structure de données et utiliser le raycast

      Voici ci-dessous le diagramme UML du voxelizer :
      <p align="center">
          <img src="https://github.com/VCityTeam/DA-POM-Legonizer/wiki/UMLVoxelizer.png" width=100% >
          </p>

## Limites

Possibilités de fonctionnalités sur le voxelizer.
 * Les faces verticales du mode 0 créent leur propres vertex, il peut donc y avoir des doublons de vertex.
 * Il n'est pas possible de choisir un angle de la height map, elle se place automatiquement dans l'axe du repère du fichier .GML

Nous aurions pu revoir l'ensemble de la structure du voxelizer, une [documentation](https://github.com/VCityTeam/DA-POM-Legonizer/wiki/Limites) est dédiée a ce sujet.

## Perfomances 

 * Le point faible de la voxelisation par lancés de rayons est la performance. En effet, sur le modèle d'une ville, si l'on souhaite une précision correct, il faut un nombre très élevés de lancés de rayons et le modèle comporte beaucoup de triangles. La partie lancés de rayon va ainsi ralentir considérablement le processus. 




