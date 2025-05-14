# 🏰 Cahier des charges – Bastion des Âges

## 1. 🎯 Introduction

- **Nom du projet** : *Bastion des Âges*
- **Contexte** : Projet de Terminale en spécialité NSI
- **Objectif** : Développer un jeu de type *Tower Defense* en Python, avec interface graphique, sons, animations et mécaniques fonctionnelles.
- **Équipe** : Téis Huet, Ewenn Sampson, Simon Vourc’h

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
- **Gestion des ressources** : gain d’argent à chaque élimination, utilisé pour poser ou améliorer des tours.
- **Système de vies** : perte de points de vie si des ennemis atteignent la fin du chemin.

### 2.3. Interface utilisateur

- Plateau de jeu affichant la carte, les chemins et les emplacements valides.
- Interface intuitive avec boutons pour lancer la vague, placer des tours, ou mettre en pause.
- Indicateurs visibles : argent, nombre de vies restantes, vague en cours.
- Menu principal (Jouer, Options, Quitter) et menu d’options (mode fenêtre ou plein écran).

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
- Coordination entre les modules : interface, tours, ennemis, monde.
- Gère les actions utilisateur et les transitions entre menus.

##### `World`
- Gère les niveaux : carte, points de vie, argent, progression.
- Fonctions clés : `process_data()` (carte), `process_enemies()` (vagues).
- Attributs : `health`, `money`, `level`, `enemy_list`, `waypoints`.

##### `Enemy`
- Classe représentant chaque ennemi.
- Attributs : position, type, vie, vitesse.
- Fonction : `update()` pour le déplacement automatique et la prise de dégâts.

##### `Turret`
- Classe représentant une tour de défense.
- Gère la détection des ennemis à portée et le déclenchement des effets (ralentissement, zone, etc.).
- Attributs : type (`colosse`, `artillerie`, `lancier`), portée, cadence, niveau.
- Fonction : `update()` pour effectuer les actions de la tour.

##### `Button` et `ToggleButton`
- Composants de l’interface graphique (menus, options, achat de tours).
- Gèrent les interactions clics et états actifs/inactifs.

### 3.2. Contraintes techniques

- Jeu fluide avec une gestion stable des FPS (60 images/seconde).
- Redimensionnement dynamique de la fenêtre avec `scale_x` et `scale_y`.
- Utilisation de Pygame pour l'affichage, les sons, les animations et les événements.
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

## 5. 🔮 Pistes d’amélioration

- Ajout d’un système d’amélioration des tours (niveau 2, niveau 3...).
- Nouvelles époques : Antiquité, Moyen-Âge, Futur...
- Système de sauvegarde de la progression du joueur.
- Editeur de cartes personnalisées avec importation `.tmj`.
- Amélioration de l’IA ennemie (ciblage, vagues intelligentes).
- Plus de types de tours avec effets spéciaux (ralentissement, poison, etc.).

---

## 6. 👥 Crédits

- **Développement** : Téis Huet, Ewenn Sampson, Simon Vourc’h
- **Graphismes** : Téis Huet (sprites et animations)
- **Organisation** : Travail collectif 
