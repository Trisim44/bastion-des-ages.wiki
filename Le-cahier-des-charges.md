# Cahier des charges #

### Ergonomie du jeu ###

- le jeu propose un menu option dans lequel on peut ajuster la taille de la fenêtre du jeu ( fenêtré ou pleine écran )
- le jeu affiche un menu principale avec 3 boutons ( Jouer, Option, Quitter )

### Graphismes et ambiance ###

- le jeu est basé sur un design pixélisé avec thème préhistoire 
- les sons sont adaptés à l'environnement et aux actions effectuer sur le jeu ( bouton achat, menu pause, menu options )

### Les défenses ###

- Le colosse
- l'artillerie
- le lancier

### Les ennemis ###

- Le tigre à dents de sabre
- l'oiseau préhistorique
- le mammouth 

### Explications du code ###

- Pour chaque animation : Téis à créée un spritesheet qu'on découpe selon le nombre d'image et qui, mit bout à bout donne une image animé.
- Pour faire cela on a du mettre dans notre class Turret une fonction qui permet qui load les images et selon le type de défense les découpé car toutes les défenses n'ont pas le même nombre de frame.
- Pour suivre les waypoints, c'est à dire le chemin par lequel passe les ennemies, on à du superposer notre carte sur un logiciel et séléctionné des points pour dessiner notre chemin à la suite de cela, on en extrait un fichier tmj qu'on va ouvrir avec json.load(file).
- Pour 



