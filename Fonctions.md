# Fonctions

## Classes

* [Dungeon](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#dungeon)
* [Room](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#room)
* [Character](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#character)
  * [Player](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#player)
  * [Enemy](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#enemy)
* [Chest](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#chest)
* [Inventory](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#inventory)
  * [Item](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#item)
    * [Sword](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#sword)
    * [Potion](https://github.com/CPNV-ES/tales-of-senylan/wiki/Fonctions#potion)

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



## Player

### int GetDamagePoints(GameTime g)

Description : Retourne la valeur des dégâts si l'attaque est faisable (un cooldown est dessus pour éviter le spamming des attaques).  
Réaction : Le joueur inflige des dégâts au monstre attaqué.


## Enemy

### bool ShouldChangeDirection(GameTime g)

Description : Change la direction de l'ennemi.  
Réaction : L'ennemi change de direction quand il arrive à la fin de son itinéraire. 

### bool HasCompletedLap()

Description : Retourne un booléen si toutes les directions ont été complétées.
Réaction : Une fois que l'ennemi a fini son parcours, cette fonction va dire qu'il pourra recommencer son parcours.

## Chest

### void Destroy()

Description : Détruit l'objet coffre une fois que le joueur a ouvert le coffre.  
Réaction : Le joueur ouvre le coffre, ce dernier disparaît du jeu.

## Inventory

### vois AddItem(Item[] items)

Description : Ajoute dans l'inventaire des objets récupérés dans un coffre.  
Réaction : Le joueur ouvre un coffre et se voit avoir des objets supplémentaire dans son inventaire.

## Item

### override int GetHashCode()

Description : Override de la méthode GetHashCode pour que les objets portant le même nom n'ajoutent pas un nouvel Item dans l'inventaire mais augmente la quantité (comme dans Minecraft).  
Réaction : -

### override bool Equals(object? obj)

Description : Même raison que GetHashCode. Ces deux méthodes vont de pair pour le dictionaire.  
Réaction : -

## Sword

-

## Potion

-