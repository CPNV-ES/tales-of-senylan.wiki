# Fonctions

## Classes

* Dungeon
* Room
* Character
  * Player
  * Enemy
* Chest
* Inventory
  * Item
    * Sword
    * Potion

## Dungeon

### VisitRoom()

Description : 
Réaction :

## Room

### void HandleMovementInput(GameTime g)

Description : Gestion du déplacement du joueur dans la salle.  
Réaction : Le joueur se déplace dans la salle en appuyant sur les touches (données dans cette fonction). 

### void HandleUIInput(GameTime g)

Description : Gestion des interactions du joueur (Ouverture menu/fermeture...).  
Réaction : Le joueur ouvre son inventaire.

### void HandleWallCollision(Player p)

Description : Gestion de la collision du joueur au mur.  
Réaction : Quand le joueur rentre dans le mur, il est repoussé à une certaine distance.

## Character

### void DrawHitbox(SpriteBatch sp)

Description : Affichage de la hitbox du joueur (utilisé pour du débogage).  
Réaction : En jeu, le joueur aura un rectangle autour de lui.

### bool IsCollided(RectangleF RF)

Description : Détection de la collision entre le joueur et les monstres/murs... Un paramètre RectangleF est demandée pour vérifier la collision. Retourne une valeur true ou false si le joueur est en collision ou non.  
Réaction : Si le joueur rentre en contact avec un ennemi, il pourra le frapper.

### 

Description :
Réaction :

## Player

### 

Description :
Réaction :

