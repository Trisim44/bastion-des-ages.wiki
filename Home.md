# 🏰 Cahier des charges – Bastion des Âges

## 1. 🎯 Introduction

- **Nom du projet** : *Bastion des Âges*
- **Contexte** : Projet de Terminale en spécialité NSI
- **Objectif** : Développer un jeu de type *Tower Defense* en Python, avec interface graphique, sons, animations et mécaniques fonctionnelles.
- **Équipe** : Téis, Ewenn, Simon

---

![Bastion des Âges - Tower Defence 14_05_2025 22_14_24](https://github.com/user-attachments/assets/89f71c34-e9a7-4875-8673-9e904cc3a95d)

---

## 2. 📋 Cahier des charges fonctionnel

### 2.1. Description générale du jeu

- Jeu de stratégie où le joueur place des tours pour défendre un chemin contre des vagues d’ennemis.
- Les ennemis avancent automatiquement sur un trajet fixe et doivent être éliminés avant d'atteindre la fin du parcours.
- Chaque tour a des caractéristiques différentes (dommages, portée, cadence...).

### 2.2. Fonctionnalités principales

- **Système de vagues** : apparition progressive d’ennemis, avec une difficulté croissante.
- **Placement des tours** : le joueur peut acheter et placer des tours sur des emplacements prédéfinis.
- **Types d’ennemis** : différents ennemis avec vitesses et résistances variées.
- **Gestion des ressources** : gain d’argent à chaque élimination, utilisé pour poser des défenses. Possibilité de vendre ses défenses avec une remise de 50%.
- **Système de vies** : perte de points de vie si des ennemis atteignent la fin du chemin.
- **Accélération des vagues** : appuyer sur la touche `espace` pour accélérer le jeu.

### 2.3. Interface utilisateur

- Plateau de jeu affichant la carte, les chemins et les emplacements valides.
- Interface intuitive avec boutons pour lancer la vague, placer des tours, ou mettre en pause.
- Indicateurs visibles : argent, nombre de vies restantes.
- Menu principal (Jouer, Options, Quitter) et menu d’options (mode fenêtre ou plein écran), ainsi que le réglage du son.

### 2.4. Graphismes et ambiance

- Style graphique pixel art sur le thème de la Préhistoire.
- Sons adaptés aux actions du joueur : clics, achats, pause, victoire, etc.
- Animations fluides pour les tourelles, la pause, le menu et les vagues.

---

## 3. 🧑‍💻 Cahier des charges technique

### 3.1. Architecture du code

Le fichier `main.py` contrôle le jeu et gère :

- Les événements utilisateur (clavier, souris, redimensionnement).
- L’affichage à chaque frame via la boucle de jeu.
- Les états du jeu : menu, options, en jeu, pause, victoire/défaite.

#### Principaux modules :

##### `main.py`
- Point d’entrée du programme et boucle principale.
- Coordination entre les modules : interface, défenses, ennemis, world et les boutons.
- Gère les actions utilisateur et les transitions entre menus.
- Gère l'importation des `sprites` ainsi que les différentes animation comme le fondue...

##### `World`
- Gère les niveaux : carte, points de vie, argent, progression.
- Fonctions clés : `process_data()` (carte), `process_enemies()` (vagues).
- Attributs : `health`, `money`, `level`, `enemy_list`, `waypoints`,`game_speed`.

##### `Enemy`
- Classe représentant chaque ennemi.
- Attributs : `position`, `enemy_type`, `health`, `speed`.
- Fonction : `update()` pour le déplacement automatique et la prise de dégâts.

##### `Turret`
- Classe représentant une tour de défense.
- Gère la détection des ennemis à portée et le déclenchement des effets (ralentissement, zone, etc.).
- Attributs : type (`colosse`, `artillerie`, `lancier`), portée, cadence, niveau.
- Fonction : `update()` pour effectuer toutes les actions de la défense.

##### `Button` et `ToggleButton`
- Composants de l’interface graphique (menus, options, achat de tours).
- Gèrent les interactions clics et états actifs/inactifs.
- Le `ToggleButton` sert à l'achat des tourelles pour faire un sprite sheet en 2 parties, une partie grisé lorsqu'on ne peux acheter de défense et une partie normale lorsque qu'on a assez d'argent pour acheter une défense

### 3.2. Contraintes techniques

- Jeu fluide avec une gestion stable des FPS (60 images/seconde).
- Redimensionnement dynamique de la fenêtre avec `scale_x` et `scale_y`.
- Utilisation de Pygame pour l'affichage, les sons, les animations et les événements.
- Utilisation de win32gui ainsi que win32con pour avoir une fenêtre flexible du jeu. (`pip install win32`)
- Toutes les ressources (images, sons, cartes) doivent être correctement chargées.

### 3.3. Explication de certaines mécaniques internes

- **Animations** : chaque animation est composée d’un *spritesheet* découpé en frames, puis affiché dans une boucle avec un timer (`PLACEMENT_ANIM_INTERVAL`).
- **Tourelles** : chaque type de défense utilise un *spritesheet* différent avec un nombre de frames adapté.
- **Déplacement des ennemis** : les chemins sont définis par des points (`waypoints`) extraits d’un fichier `.tmj` (Tiled Map Editor), lu via `json.load()`.

---

## 4. 🖼️ Interface graphique (GUI)

- Interface affichée via Pygame avec couches superposées (fond, carte, ennemis, tourelles, interface).
- Boutons cliquables dynamiquement redimensionnés (plein écran ou fenêtre).
- Système d’animation d’ouverture de menus et de transitions.
- Affichage du texte via une police pixelisée personnalisée (`minecraft_font.ttf`).

---

## 5. 🕹️ Comment jouer ?

### [⬇️ Télécharger le projet (ZIP)](https://drive.google.com/uc?export=download&id=1eoxmmyLams6bHKEhLJfRwzPMJkPjoYOf
)

1. Lancer le jeu avec le fichier `main.py` dans un éditeur python, si ce n'est pas déjà fait, installer pygame et win32 avec la commande `pip install` dans un terminale

2. Pour commencer appuyer sur **JOUER**
---
![Bastion des Âges - Tower Defence 14_05_2025 22_14_24](https://github.com/user-attachments/assets/f33088dd-154a-42e2-9d9a-2bc860b8463a)
---
3. Pour accéder aux paramètres, cliquer sur la roue dentée
---
![Bastion des Âges - Tower Defence 14_05_2025 22_15_08](https://github.com/user-attachments/assets/32d42e5a-02f8-479c-a36e-88472598cdeb)
---
4. Ensuite dans les paramètres : vous pouvez régler le son ainsi que la fenêtre du jeu (fenêtré ou plein écran).
---
![Bastion des Âges - Tower Defence 14_05_2025 22_15_25](https://github.com/user-attachments/assets/a2b9e861-b5a3-4ad3-8fd5-3b7857105949)
---
5. Pour lancer la première vague appuyer sur **COMMENCER**
---
![Bastion des Âges - Tower Defence 14_05_2025 22_15_34](https://github.com/user-attachments/assets/216da6a7-c119-443a-a338-76ae215dc82b)
---
6. Pour acheter des défenses : vous pouvez aller dans le magasin et choisir les défenses que vous souhaitez et les positionnés dans les zones rouges.
---
![Bastion des Âges - Tower Defence 14_05_2025 22_15_43](https://github.com/user-attachments/assets/7b364e76-f35c-412d-a022-323843fa795f)
---
7. Maintenant il ne vous reste plus qu'à jouer ! Si le jeu est trop lent, appuyer sur **ESPACE** pour accélérer la vitesse de la vague !
---
![Bastion des Âges - Tower Defence 14_05_2025 22_15_59](https://github.com/user-attachments/assets/0648f115-5230-45a0-a0dc-57694a8e6951)
---

## 6. 🔮 Pistes d’amélioration

- Ajout d’un système d’amélioration des tours (niveau 2, niveau 3...).
- Nouvelles époques : Antiquité, Moyen-Âge, Futur...
- Système de sauvegarde de la progression du joueur.
- Editeur de cartes personnalisées avec importation `.tmj`.
- Amélioration de l’IA ennemie (ciblage, vagues intelligentes).
- Plus de types de tours avec effets spéciaux (ralentissement, poison, etc.).

---

## 7. 👥 Crédits

- **Développement** : Téis, Ewenn, Simon
- **Graphismes** : Téis (sprites et animations)
- **Organisation** : Travail collectif 
