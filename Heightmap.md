# Heightmap

  * ## Objectifs
    Le but de ce module est de transformer les données 3D triangulés en une heightmap. Il existe plusieurs paramètres pour que l'utilisateur puisse décider de la taille de la grille. Il reste toutefois simple d'utilisation. Le module écrit la heightmap dans un fichier csv</br>

 * ## Exécution
    ```sh
    cd DA-POM-Legonizer/x64/Debug
    ./<executable> [MYFILE.gml] --heightmap[OPTIONS] 
    ```
    ### Exemples : 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --heightmap 100 100 50 ``` 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --heightmap 100 100 50 output/heightmap.csv  ```
  

    
  * ## Paramètres
  
    | Options | optionnel | type | par défaut | données membre |
    | --- | --- | --- | --- | --- |
    | Nombre de lancés de rayons de X | non | int | 100 | mapSizeX |
    | Nombre de lancés de rayons de Y | non | int | 100 | mapSizeY |
    | Nombre de découpage en hauteur | non | int | 50 | horizontalStep |
    | Nom de fichier en sortie de la heigtmap (.csv) | oui | std::string | output/heightmap.csv| fileNameCSV


  * ## Debug

    Le module intègre également le paramètre debug, qui permet d'afficher plus de détails lors de son fonctionnement. 

      ### Exemples : 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --heightmap 100 100 50 ``` 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --heightmap 100 100 50 output/heightmap.csv  ```

  * ## Fonctionnement 

    * ### Principe

      On exécute des lancés de rayon de manière quadrillé sur les triangles. A partir de cela nous pouvons avoir une heightmap indiquant le point le plus haut de chaque cube. Nous effectuons un nouveaux maillage a partir de cette heightmap pour enfin la transformer en un fichier .obj de manière voxelisé.

    * ### Lien avec triangulation 
        Le module triangulate nous permet de calculer les bornes du modele ```.gml``` pour savoir a partir de quelles positions l'algorithme doit lancer les rayons. L'utilisateur n'a plus qu'a décider combien de rayons il souhaite utiliser sur l'axe X et sur l'axe Y. Enfin la hauteur est aussi calculé, l'utilisateur peut le selectionner le nombres de pas qu'il souhaite sur l'axe vertical

   

    * ### Architecture
      Les fichiers ajoutés se sépare en deux catégories principales : 
         * Le Raycast provenant de 3DUSE et adapté pour être intégré dans notre application
         * Notre code qui permet d'établir la grille et la structure de donnée (tableau en 2D)

      Voici ci-dessous le diagramme UML du voxelizer :
      <p align="center">
          <img src="https://github.com/VCityTeam/DA-POM-Legonizer/wiki/UMLraycast.png" width=100% >
          </p>

## Limites

Possibilités de fonctionnalités sur le voxelizer.
 * Les faces verticales du mode 0 créent leur propres vertex, il peut donc y avoir des doublons de vertex.
 * Il n'est pas possible de choisir un angle de la height map, elle se place automatiquement dans l'axe du repère du fichier .GML

Nous aurions pu revoir l'ensemble de la structure du voxelizer, une [documentation](https://github.com/VCityTeam/DA-POM-Legonizer/wiki/Limites) est dédiée a ce sujet.

## Perfomances 

 * Les lancers de rayons sont assez couteux en terme d'utilisation de processeur. Cela rend la construction de la heightmap d'un quartier de Lyon très compliqué.




