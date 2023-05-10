# Editer/créer des niveaux

Les niveaux sont complétement généré depuis des fichiers JSON se trouvant dans le dossier "res/Levels" du jeu.

Le niveau initial est le niveau "mainLevel". Les suivants sont choisi selon la zone de chargement du précédant.

Un éditeur de niveau simple peut être trouvé [ici](https://github.com/NoahBlattner/WorldBuildr).

## JSON
Les fichiers JSON contiennent les valeurs suivantes : 
* background: Le chemin vers l'image utilisé comme arrière-fond depuis le dossier "res/images".
* sceneWidth: La largeur de la scène.
* sceneHeight: La hauteur de la scène.
* sprites: Liste des sprites à charger dans la scène.
  Chaque élément sprite contient les valeurs suivantes:
  * opacity: La transparence du Sprite.
  * rotation: La rotation à appliquer au Sprite.
  * scale: Le multiplicateur de taille à appliquer au Sprite.
  * tag: Le tag du Sprite qui permet de définir des options additionnelles.
  * textureName: Le chemin vers l'image utilisé pour le Sprite depuis le dossier "res/images".
  * x: La position x du Sprite dans la scène.
  * y: La position y du Sprite dans la scène.
  * z-index: L'élévation du Sprite.
* tags: Une liste optionnel des tags différents utilisés. Cette liste n'a aucune utilité dans le jeu mais est utilisé par l'éditeur de niveau [l'éditeur de niveau](https://github.com/NoahBlattner/WorldBuildr)

## Tags
Le tag d'un Sprite définit le type de Sprite généré.
Voici une liste des Sprites que l'on peut générer avec leur tag et leurs paramètres:
* **Player **: Cré un joueur.
* **DirectionalCollider **: Cré un Sprite avec des collisions d'entité directionnel.
  * -TopBottomLeftRight: Les mots clé top, bottom, left, right définissent quel coté du Sprites ont des collisions. Si le mot clé est présent, la direction correspondante bloque les entités comme le joueur.
* **BlockAll**: Cré un Sprite qui bloque tout autres Sprite ou entité.
* **KillZone**: Cré un Sprite qui tue le joueur lorsqu'il entre en contacte avec celui-ci.
* **LevelTrigger**: Cré un Sprite qui charge un autre niveau lorsque le joueur entre en contacte avec celui-ci.
  * -[LevelName]: Le nom du niveau à charger

Si le tag n'est d'aucune de ces catégories, un Sprites est généré avec qui aura comme type de collision le nom du tag.  
Si le tag est vide, un Sprite sans collisions est généré.

### Paramètres général
Il existe des paramètres général que l'on peut ajouter à tout tag.
Ceci peut être fait en mettant un point d'interrogation à la fin du tag de base, suivit par les paramètres général. Si l'on souhaite en ajouter plusieurs, il faut les séparer par le signe "&".

Voici les paramètres général:
* **Anim**: Ce paramètre permet de créer un Sprite animé. Pour que celui-ci fonctionne comme il faut, l'image du Sprite doit contenir tout les frames de l'animation. Ensuite, le mot clé "Anim" doit être suivit par ":" ainsi que les durées de chaque frame de l'animation en millisecondes, séparé par une virgule.  
Ex: "KillZone?Anim:50,50" -> Une zone de mort avec une image animé contenant 2 frames qui s'affichent pendant 50ms chacune.
