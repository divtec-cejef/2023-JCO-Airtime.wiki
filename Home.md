# Editer/créer des niveaux

Les niveaux sont complétement généré depuis des fichiers JSON se trouvant dans le dossier "res/Levels" du jeu.

Le niveau initial est le niveau "mainLevel". Les suivants sont choisi selon la zone de chargement du précédant.

Un éditeur de niveau simple peut être trouvé [ici](https://github.com/NoahBlattner/WorldBuildr)

## JSON
Les fichiers JSON contiennent les valeurs suivantes : 
* background: Le chemin vers l'image utilisé comme arrière-fond depuis le dossier "res/images".
* sceneWidth: La largeur de la scène.
* sceneHeight: La hauteur de la scène.
* sprites: Liste des sprites à charger dans la scène.
  Chaque élément sprite contient les valeurs suivantes:
  * rotation: La rotation à appliquer au Sprite.
  * scale: Le multiplicateur de taille à appliquer au Sprite.
  * tag: Le tag du Sprite qui permet de définir des options additionnelles.
  * textureName: Le chemin vers l'image utilisé pour le Sprite depuis le dossier "res/images".
  * x: La position x du Sprite dans la scène.
  * y: La position y du Sprite dans la scène.
* tags: Une liste optionnel des tags différents utilisés. Cette liste n'a aucune utilité dans le jeu mais est utilisé par l'éditeur de niveau [WorldBuildr](https://github.com/NoahBlattner/WorldBuildr)
