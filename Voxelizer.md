# Voxelizer

  * ## Exécution
    ```sh
    cd DA-POM-Legonizer/x64/Debug
    ./<executable> [MYFILE.gml] --voxelizer[OPTIONS] 
    ```
    ### Exemples : 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --voxelizer 100 100 50 1 1 ``` 
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --voxelizer 100 100 50 1 1 output/heightmap.csv ```
      * ``` ./data/citygml/99_MAIRIE_VAULX_EN_VELIN.gml --voxelizer 100 100 50 1 1 output/heightmap.csv output/result.obj ```
  
  * ## Objectifs
    Le but de ce module est de transformer les données 3D en un modèle [voxelisé](https://fr.wikipedia.org/wiki/Voxel).
    
  * ## Paramètres
  
    | Options | optionnel | type | par défaut | Commande |
    | --- | --- | --- | --- | --- |
    | Nombre de lancés de rayons de X | non | int | 100 | mapSizeX |
    | Nombre de lancés de rayons de Y | non | int | 100 | mapSizeY |
    | Nombre de découpage en hauteur | non | int | 1 | horizontalStep |
    | Mode de remaillage | non | int | 1 | gridmode|
    | Matériaux différents pour le sol et les bâtiments | non | bool | 1 | material |
    | Nom de fichier en sortie de la heigtmap (.csv) | oui | std::string | output/heightmap.csv| fileNameCSV
    | Nom de fichier en sortie (.obj) | oui | std::string | output/result.obj | outPutFileName

  * ## Fonctionnement 

    * ### Principe

      On execute des lancés de rayon de manière quadrillé sur les triangles. A partir de cela nous pouvons avoir une heightmap indiquant le point le plus haut de chaque cube. Nous effectuons un nouveaux maillage a partir de cette heightmap pour enfin la transformer en un fichier .obj de manière voxelisé.

    * ### Agencement des faces (gridMode)

      Les vertex de la face du haut (RectangleFace.top dans notre structure de données) utilisent les vertex de leur précédent voisin dans la colonne ou dans la ligne pour optimiser la taille des données et éviter les doublons.

      * **mode 0** (voir schéma ci dessous) :
          * On calcule la différence de hauteur entre les faces
          * On la découpe en fonction du nombre de part que l'utilisateur souhaite découper

      * **mode 1** 
          * On calcule la différence de hauteur entre les faces
          * On lie une case a une deuxième si elles ont une hauteur différente
    * ### UV
        Le maillage est différencié en 2 types de matériaux : 
            * Un matériau pour le sol
            * Un matériau pour les batiments

    * ### Architecture
      Les fichiers ajoutés se sépare en deux catégories principales : 
         * Le Raycast provenant de 3DUSE et adapté pour être intégré dans notre application
         * Notre code qui permet d'établir une nouvelle structure de données et utiliser le raycast

      Voici ci-dessous le diagramme du voxelizer


    




