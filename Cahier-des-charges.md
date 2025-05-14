# 🏰 Cahier des charges : Tower Defence

## 1. Introduction

- Nom du projet : "Bastion des Âges"
- Contexte : Projet de terminale en spécialité NSI
- Objectif du projet: Développer un jeu de type Tower Defense en Python, avec une interface graphique et des mécaniques de jeu fonctionnelles
- Équipe : Téis Huet, Ewenn Sampson, Simon Vourc’h

## 2. Cahier des charges fonctionnel

## 2.1. Description générale du jeu

- Un jeu où le joueur place des tours pour défendre un chemin contre des vagues d’ennemis.
- Chaque tour a des caractéristiques différentes (dommages, vitesse d’attaque, portée...).
- Les ennemis suivent un trajet prédéfini et doivent être éliminés avant d’atteindre l’arrivée.

## 2.2. Fonctionnalités principales

- Système de vagues : apparition progressive des ennemis avec difficulté croissante.
- Placement des tours : le joueur peut acheter et placer des tours sur une grille avec des emplacements pré-définis.
- Types d’ennemis : plusieurs ennemis avec différentes vitesses et résistances.
- Gestion des ressources : gain d’argent à chaque ennemi éliminé pour acheter des tours.
- Système de vies : perte de vies si un ennemi atteint la fin du parcours.
- Interface graphique : affichage des informations (argent, tours disponibles, vagues restantes).

## 2.3. Interface utilisateur

- Affichage du plateau de jeu (grille avec chemins prédéfinis).
- Boutons et menus pour acheter des tours, lancer une vague, mettre en pause.
- Indicateurs : score, argent, nombre de vies restantes.

### Ergonomie du jeu 

- le jeu propose un menu option dans lequel on peut ajuster la taille de la fenêtre du jeu ( fenêtré ou pleine écran )
- le jeu affiche un menu principale avec 3 boutons ( Jouer, Option, Quitter )

### Graphismes et ambiance 

- le jeu est basé sur un design pixélisé avec thème préhistoire 
- les sons sont adaptés à l'environnement et aux actions effectuer sur le jeu ( bouton achat, menu pause, menu options )

## 3. Cahier des charges techniques

### 3.1. Architecture du code

### Boucle principale

Le fichier `main.py` contient la boucle de jeu qui :
- Rafraîchit l’affichage à chaque frame.
- Gère les événements utilisateur (clics, fermeture, clavier).
- Met à jour les entités (ennemis, défenses).

## Modules principaux

### `main.py`
- Contient la boucle principale du jeu (`while run:`) avec les différents états du jeu (`ACTMENU`, `ACTRUN`, `ACTOPTION`).

- Gère tous les événements utilisateurs : clics, touches, redimensionnement, pause, etc.

- Coordonne tous les éléments affichés à l’écran.

### `World`
- Gère l’environnement de jeu (carte, santé du joueur, argent, vagues ennemies).

- Fonction : `process_data()` pour charger la carte, `process_enemies()` pour gérer les vagues.

- Attributs : `health`, `money`, `level`, `enemy_list`, `waypoints`.

### `Enemy`
- Classe pour les ennemis : `sprite`, barre de vie, comportement.

- Attributs : vie, position, vitesse, type.

- Fonction : `update()` pour avancer sur le chemin et recevoir des dégâts.

### `Turret`
- Gère le comportement des défenses:

- Placement, détection d’ennemis, tirs de projectiles.

- Fonction : `update()` pour viser et tirer.

- Attributs : niveau, type (colosse, artillerie, lancier), cadence de tir, portée.

## 3.2. Contraintes techniques

- Le jeu doit être fluide avec une bonne gestion des FPS.
- Code optimisé pour éviter les ralentissements.
- Interface lisible et ergonomique.
- Gérer toutes les animations et les sons ( défenses, ennemis, interface...)

## 3.3 Explication de notre code

- Pour chaque animation : Téis à créée un spritesheet qu'on découpe selon le nombre d'image et qui, mit bout à bout donne une image animé.
- Pour faire cela on a du mettre dans notre class Turret une fonction qui permet qui load les images et selon le type de défense les découpé car toutes les défenses n'ont pas le même nombre de frame.
- Pour suivre les waypoints, c'est à dire le chemin par lequel passe les ennemies, on à du superposer notre carte sur un logiciel et séléctionné des points pour dessiner notre chemin à la suite de cela, on en extrait un fichier tmj qu'on va ouvrir avec json.load(file).

## 4. Interface utilisateur

- Affichage des ressources (argent, score, vie).
- Boutons pour poser des tours.
- Indication de la vague en cours.
- Messages de victoire/défaite.