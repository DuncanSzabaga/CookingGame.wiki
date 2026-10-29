# Game Objects List

## Player

| **Player** |  |
|---|---|
| **Description** | Will represent the player's character. |
| **Tags** | Player |
| **Required Components** | CharacterBody2D<br>AnimatedSprite2D<br>CollisionShape2D<br>Camera2D<br> |
| **Related Game Objects** |N/A |
| **Parent** | Level |
| **Children** | Enemy |
| **Associations** | EnemyRat<br>PowerUp<br>Obstacle<br>Level Manager<br> Health UI |
| **Comments** | This player is used throughout the different levels. |

## Enemy (prefab)

| **Enemy** | |
|---|---|
| **Description** | Will represent an enemy that moves after the player and can attack the player. |
| **Tags** | Enemy |
| **Required Components** | CharacterBody2D<br>AnimatedSprite2D<br>CollisionShape2D |
| **Related Game Objects** |N/A |
| **Parent** | Player |
| **Children** |N/A |
| **Associations** | Player |
| **Comments** | Enemies move after the player moves. They can do an attack that damages the player. |

## PowerUp (prefab)

| **PowerUp** | |
|---|---|
| **Description** | Collectible power up for the player. |
| **Tags** | PowerUp |
| **Required Components** | CharacterBody2D<br>Collision<br>Sprite2D |
| **Related Game Objects** |N/A |
| **Parent** | Level |
| **Children** |N/A |
| **Associations** | Player |
| **Comments** | The player can collect the power up and use them for effects. |

## Projectile (prefab)

| **Projectile** | |
|---|---|
| **Description** | Projectile that will go in a set path and activates once stepped on a certain tile or after a certain number of steps. |
| **Tags** | Projectile |
| **Required Components** | CharacterBody2D<br>CollisionShape2D<br>Sprite2D |
| **Related Game Objects** |N/A |
| **Parent** | Level |
| **Children** |N/A |
| **Associations** | Player |
| **Comments** | Damages the player on collision. |

## Obstacle (prefab)

| **Obstacle** | |
|---|---|
| **Description** | Obstacles in the levels that can be interacted with by the player. |
| **Tags** | Obstacle |
| **Required Components** | CharacterBody2D<br>CollisionShape2D<br>Sprite2D |
| **Related Game Objects** |N/A |
| **Parent** | Level |
| **Children** |N/A |
| **Associations** | Player |
| **Comments** | Obstacles may have different possible interactions. |

## Level Manager

| **Level Manager** | |
|---|---|
| **Description** | Will manage the current level |
| **Tags** | Level Manager |
| **Required Components** | Node2D<br>TileMap<br>TileLayer<br>PhysicsLayer |
| **Related Game Objects** |N/A |
| **Parent** | Scene Manager |
| **Children** | Player<br>Enemy Rat<br>Power-Up<br>Obstacle<br>Projectile |
| **Associations** | Main Menu<br>Player |
| **Comments** |winning, losing, pausing, and respawning. |

## Main Menu

| **Main Menu** | |
|---|---|
| **Description** |games main menu screen. |
| **Tags** | Main Menu |
| **Required Components** | Control<br>Background<br>Sprite2D<br>Title<br>start button<br>quit button<br>AudioStreamPlayer2D |
| **Related Game Objects** |N/A |
| **Parent** | Scene Manager |
| **Children** |N/A |
| **Associations** | Level<br>Scene Manager |
| **Comments** |player can start or quit the game. |


***

# Components List

## Node2D

| **Node2D** |  |
|---|---|
| **Description** | A 2D game object, inherited by all 2D-related nodes.|
| **Requires** | N/A |
| **Comments** | Provided by Godot. Base node for all objects. |

## CharacterBody2D

| **CharacterBody2D** |  |
|---|---|
| **Description** | A 2D physics body specialized for characters moved by script.|
| **Requires** | Node2D |
| **Comments** | Provided by Godot. Used for all objects visible in levels. |

## CollisionShape2D

| **CollisionShape2D** |  |
|---|---|
| **Description** | A node that provides a Shape2D to a CollisionObject2D parent..|
| **Requires** | Node2D |
| **Comments** | Provided by Godot. Used for all objects visible in levels. |

## Sprite2D

| **Sprite2D** |  |
|---|---|
| **Description** | General-purpose sprite node.|
| **Requires** | Node2D |
| **Comments** | Provided by Godot. Used for all stationary objects. |

## AnimatedSprite2D

| **AnimatedSprite2D** |  |
|---|---|
| **Description** | Sprite node that contains multiple textures as frames to play for animation.|
| **Requires** | Node2D |
| **Comments** | Provided by Godot. Used for all moving objects. |

## Camera2D

| **Camera2D** |  |
|---|---|
| **Description** | Camera node for 2D scenes.|
| **Requires** | Node2D |
| **Comments** | Provided by Godot. Attached to the player. |

## AudioStreamPlayer2D

| **AnimatedSprite2D** |  |
|---|---|
| **Description** | Plays positional sound in 2D space.|
| **Requires** | Node2D |
| **Comments** | Provided by Godot. Will play noises related to the player. |

## TileMapLayer

| **TileMapLayer** |  |
|---|---|
| **Description** | Node for 2D tile-based maps. |
| **Requires** | Node2D |
| **Comments** | Provided by Godot. Holds a TileSet. |

## PhysicsLayer

| **PhysicsLayer** |  |
|---|---|
| **Description** | Handles object collision with tiles. |
| **Requires** | TileMapLayer |
| **Comments** | Provided by Godot. Used for level walls and boundaries. |

## CustomDataLayer

| **CustomDataLayer** |  |
|---|---|
| **Description** | Assigns values to tiles. |
| **Requires** | TileMapLayer |
| **Comments** | Provided by Godot. Used to specify tile effects. |

## Label

| **Label** |  |
|---|---|
| **Description** | A control for displaying plain text.|
| **Requires** | Node |
| **Comments** | Provided by Godot. Used for main menu. |

## Button

| **Button** |  |
|---|---|
| **Description** | A themed button that can contain text and an icon.|
| **Requires** | Node |
| **Comments** | Provided by Godot. Used on main menu to navigate scenes. |

## InputDirectional

| **InputDirectional** |  |
|---|---|
| **Description** | Interprets which direction the player is inputting towards.|
| **Requires** | CharacterBody2D Script |
| **Comments** | Used for both movement direction and attack direction. Utilizes Godot's native input map. |

## ReadyAttack

| **ReadyAttack** |  |
|---|---|
| **Description** | Turns the player's next input direction into an attack.|
| **Requires** | CharacterBody2D Script |
| **Comments** | Counts as an action for enemies. Utilizes Godot's native input map. |

## PlayerMovement

| **PlayerMovement** |  |
|---|---|
| **Description** | Moves the player in the direction they pressed. |
| **Requires** | InputDirectional |
| **Comments** | Plays the Player sprite's walking animation. |

## Attack

| **Attack** |  |
|---|---|
| **Description** | Attacks in the direction the player pressed. |
| **Requires** | InputDirectional |
| **Comments** | Counts as an action for enemies. |

## TakeDamage

| **TakeDamage** |  |
|---|---|
| **Description** | Updates the player's health count. |
| **Requires** | CharacterBody2D Script<br>Health |
| **Comments** | Player loses at 0 health. |

## PowerUpState

| **PowerUpState** |  |
|---|---|
| **Description** | Used to track the player's current power up status |
| **Requires** | CharacterBody2D Script<br>PowerUp |
| **Comments** | Player only holds one power up at a time. |

## DistanceToPlayer

| **DistanceToPlayer** |  |
|---|---|
| **Description** | Checks if the player is within a certain tile radius. |
| **Requires** | Player<br>CharacterBody2D Script<br>Location |
| **Comments** | Moves towards player if they are close enough. |

## EnemyMovement

| **EnemyMovement** |  |
|---|---|
| **Description** | Move the enemy to a new tile, or turn to face a different tile. |
| **Requires** | DistanceToPlayer |
| **Comments** | Enemy follows the player if in range. |

## DamagePlayer

| **DamagePlayer** |  |
|---|---|
| **Description** | Decrease the players health if collision occurs. |
| **Requires** | EnemyMovement<br>Player |
| **Comments** | Player health is decreased. |

## EnemyDamage

| **EnemyDamage** |  |
|---|---|
| **Description** | Decrease enemy health by some amount. |
| **Requires** | Health<br>Player<br>CharacterBody2D Script |
| **Comments** | Kill the enemy if their health is gone. |

## ProjectileMovement

| **ProjectileMovement** |  |
|---|---|
| **Description** | Move the projectile to a new tile. |
| **Requires** | Player<br>Location<br>CharacterBody2D Script|
| **Comments** | Projectiles follow a set path no matter what. |

## ProjectileCollision

| **ProjectileCollision** |  |
|---|---|
| **Description** | Hurt the player if they collide with the projectile. |
| **Requires** | Player<br>ProjectileMovement |
| **Comments** | Player health is decreased. |

## Activation

| **Activation** |  |
|---|---|
| **Description** | Activates the projectile. |
| **Requires** | Trigger<br>CharacterBody2D Script |
| **Comments** | Activates after number of player actions or after player moves to a specific tile. |

## Interaction

| **Interaction** |  |
|---|---|
| **Description** | Activates when the player interacts with the obstacle. |
| **Requires** | Player<br>Effect<br>CharacterBody2D Script |
| **Comments** | Effect varies based on the obstacle. |

## CollectPowerUp

| **CollectPowerUp** |  |
|---|---|
| **Description** | Collect the power up when the player collides with it. |
| **Requires** | Player<br>Effect<br>Name<br>CharacterBody2D Script |
| **Comments** | Power up will disappear after being grabbed. |

## HeartDisplay

| **HeartDisplay** |  |
|---|---|
| **Description** | Displays the player's remaining health points. |
| **Requires** | Player |
| **Comments** | Player's max health won't increase. |

## HandleWin

| **HandleWin** |  |
|---|---|
| **Description** | Handles the scenario where the player beats the level. |
| **Requires** | Script |
| **Comments** | Used for moving to the next level or beating the game. |

## HandleLose

| **HandleLose** |  |
|---|---|
| **Description** | Handles the scenario where the player loses the level. |
| **Requires** | Script |
| **Comments** | Used for resetting the level. |

## PauseGame

| **PauseGame** |  |
|---|---|
| **Description** | Pauses the player's progress. |
| **Requires** | Script |
| **Comments** | Player should be able to pause the level at any time. |

## Main Menu SceneManager

| **Main Menu SceneManager** |  |
|---|---|
| **Description** | Will handle switching scenes on the main menu|
| **Requires** | N/A |
| **Comments** | N/A |