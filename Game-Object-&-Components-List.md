# Game Objects List

## Player

| **Player** |  |
|---|---|
| **Description** | Will represent the player's character. |
| **Tags** | Player |
| **Required Components** | CharacterBody3D<br>CollisionShape3D<br>Camera3D<br> |
| **Related Game Objects** |N/A |
| **Parent** | Level |
| **Children** | |
| **Associations** | |
| **Comments** |  |

## Food Truck

| **food truck environment** | |
|---|---|
| **Description** | main environment where player prepares food. must be an enclosed space with walls, floor, a main waindow, and etc |
| **Tags** | Environment|
| **Required Components** |Node3D <br> MeshInstance3D<br>StaticBody3D<br>CollisionShape3D |
| **Related Game Objects** |Grill <br> preparation counter <br> trash can |
| **Parent** | level|
| **Children** | Grill <br> preparation counter <br> trash can|
| **Associations** | Player |
| **Comments** ||

## Grill

| **grill** | |
|---|---|
| **Description** | Station where player cooks burger|
| **Tags** | station|
| **Required Components** | Node3D,StaticBody3D, CollisionShape3D, Area3D, Camera3D, StationInteraction, GrillManager |
| **Related Game Objects** |	Burger Patty, Spatula|
| **Parent** | 	Food Truck Interior|
| **Children** |Grill Slots |
| **Associations** | Player, Station Controller|
| **Comments** ||

## preparation counter

| **Preparation Counter** | |
|---|---|
| **Description** | Station where the player assembles burgers.|
| **Tags** | Station|
| **Required Components** |Node3D, StaticBody3D, CollisionShape3D, Area3D, Camera3D, StationInteraction, PrepManager |
| **Related Game Objects** |N/A |
| **Parent** | 	Food Truck Interior|
| **Children** | |
| **Associations** | Player |
| **Comments** | |

## Ingredient Container — Reusable Scene

| **Ingredient Container** | |
|---|---|
| **Description** | Container representing an ingredient category available at the preparation counter. |
| **Tags** | Interactable<br>IngredientContainer |
| **Required Components** | Node3D<br>MeshInstance3D<br>Area3D<br>CollisionShape3D|
| **Related Game Objects** | Ingredient |
| **Parent** | Preparation Counter |
| **Children** | N/A |
| **Associations** | Player<br>Game UI<br>Level Manager |
| **Comments** |  |

## Ingredient — Reusable Scene

| **Ingredient** | |
|---|---|
| **Description** | Food item used to assemble a burger. |
| **Tags** | Ingredient<br>Draggable |
| **Required Components** | Node3D<br>MeshInstance3D<br>Area3D<br>CollisionShape3D|
| **Related Game Objects** | Burger Patty |
| **Parent** | Level while being dragged; Burger Assembly Space after placement |
| **Children** | N/A |
| **Associations** | Ingredient Container<br>Preparation Counter<br>Serving Tray<br>Trash Can |
| **Comments** |  |

| **Burger Patty** | |
|---|---|
| **Description** | patty to be cooked on the grill |
| **Tags** | Ingredient<br>Draggable<br>Cookable |
| **Required Components** | Node3D<br>MeshInstance3D<br>Area3D<br>CollisionShape3D |
| **Related Game Objects** | Ingredient |
| **Parent** | Level while being dragged; Grill Slot or Burger Assembly Space after placement |
| **Children** | N/A |
| **Associations** | Grill<br>Grill Slot<br>Preparation Counter<br>Serving Tray<br>Trash Can |
| **Comments** | should store the cooking state, each one should be assigned a point, maybe 0 for raw, 1 for burnt and over cooked, 2 for almost right, 3 for perfect. This should be accounted for when grading. aka a perfect burger would be the each ingredients perfect points added up |

## Plate / Serving Tray

| **Plate / Serving Tray** | |
|---|---|
| **Description** | Holds a completed burger and submits it for grading. |
| **Tags** | ServingTray<br>DropZone |
| **Required Components** | Node3D<br>MeshInstance3D<br>Area3D<br>CollisionShape3D<br> |
| **Related Game Objects** | Burger Assembly Space |
| **Parent** | Preparation Counter |
| **Children** | Submitted Burger while on the tray |
| **Associations** | Level Manager<br>Game UI |
| **Comments** | |

## Trash Can

| **Trash Can** | |
|---|---|
| **Description** |discards unwanted ingredients |
| **Tags** | Interactable<br>Trash<br>DropZone |
| **Required Components** | Node3D<br>MeshInstance3D<br>Area3D<br>CollisionShape3D |
| **Related Game Objects** | Ingredient<br>Burger Patty<br>Burger Assembly Space |
| **Parent** | Food Truck Interior |
| **Children** | N/A |
| **Associations** | Player<br>Audio Manager |
| **Comments** | Ex: if player is unhappy with the complete burger, or poorly cooked patty they must trash it |

## Spatula

| **Spatula** | |
|---|---|
| **Description** | represents tool used in the grill to flip the burgers |
| **Tags** | Tool |
| **Required Components** | Node3D<br>MeshInstance3D |
| **Related Game Objects** | Burger Patty |
| **Parent** | Grill |
| **Children** | N/A |
| **Associations** | Player<br>Grill |
| **Comments** ||

## Station Controller

| **Station Controller** | |
|---|---|
| **Description** | Manages entering and exiting the order, grill, and preparation stations. |
| **Tags** | Manager |
| **Required Components** | Node<br>StationController script |
| **Related Game Objects** | N/A |
| **Parent** | Level |
| **Children** | N/A |
| **Associations** | Player<br>Grill<br>Preparation Counter<br>Game UI |
| **Comments** | Allows one active station at a time. Disables movement and switches to the station camera until the player exits. |

## Level Manager

| **Level Manager** | |
|---|---|
| **Description** | Manages level setup, customer orders, timers, scoring, and outcomes. |
| **Tags** | Manager |
| **Required Components** | Node<br>Order Timers<br>LevelSetup<br>OrderManager<br>ScoreManager<br>HandleWin<br>HandleLose |
| **Related Game Objects** | N/A |
| **Parent** | Level |
| **Children** | N/A |
| **Associations** |Serving Tray<br>Game UI<br>Scene Manager<br>Audio Manager |
| **Comments** | Tracks accuracy and completion time. Once all orders are resolved, compares the score with the level requirement. |

## Game UI

| **Game UI** | |
|---|---|
| **Description** | Displays information needed during gameplay. |
| **Tags** | UI |
| **Required Components** | CanvasLayer<br>Control<br>Label<br>Button<br>TextureRect<br>ProgressBar<br>UpdateHUD |
| **Related Game Objects** | Pause Menu |
| **Parent** | Level |
| **Children** | Pause Menu |
| **Associations** | Level Manager<br>Station Controller<br>Ingredient Containers<br>Audio Manager |
| **Comments** | |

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



## PlayerMovement

| **PlayerMovement** |  |
|---|---|
| **Description** | Moves the player in the direction they pressed. |
| **Requires** | InputDirectional |
| **Comments** | Plays the Player sprite's walking animation. |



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