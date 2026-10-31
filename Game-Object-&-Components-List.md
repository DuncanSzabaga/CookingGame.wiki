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


## Node

| **Node** | |
|---|---|
| **Description** | Base node used to organize scenes and run scripts. |
| **Requires** | N/A |
| **Comments** |  |

## Node3D

| **Node3D** | |
|---|---|
| **Description** | Base node for objects with a position, rotation, and scale in 3D space. |
| **Requires** | N/A |
| **Comments** |  |

## CharacterBody3D

| **CharacterBody3D** | |
|---|---|
| **Description** | Physics body designed for character |
| **Requires** | CollisionShape3D for physical collision<br>Movement script |
| **Comments** |  |

## MeshInstance3D

| **MeshInstance3D** | |
|---|---|
| **Description** | Displays a 3D mesh (defines an object's shape) |
| **Requires** | Mesh resource |
| **Comments** | |

## StaticBody3D

| **StaticBody3D** | |
|---|---|
| **Description** | Used for bodies that don't move and are static |
| **Requires** | CollisionShape3D for physical collision |
| **Comments** | could be used for the walls, floors and any other unmovables  |

## CollisionShape3D

| **CollisionShape3D** | |
|---|---|
| **Description** | Supplies a collision or detection shape to a physics body or Area3D. |
| **Requires** | CollisionObject3D parent, such as CharacterBody3D, StaticBody3D|
| **Comments** ||

## Area3D

| **Area3D** | |
|---|---|
| **Description** | Detects overlapping physics bodies or other areas |
| **Requires** | CollisionShape3D |
| **Comments** |  |

## Camera3D

| **Camera3D** | |
|---|---|
| **Description** | camera for the player |
| **Requires** | N/A |
| **Comments** |  |

## Marker3D

| **Marker3D** | |
|---|---|
| **Description** | Marks a position and orientation in 3D space. |
| **Requires** | N/A |
| **Comments** | |

## Timer

| **Timer** | |
|---|---|
| **Description** | used to signal how much time player has in game. |
| **Requires** |duration|
| **Comments** |  |

## CanvasLayer

| **CanvasLayer** | |
|---|---|
| **Description** | Places 2D interface elements on a separate canvas layer. |
| **Requires** | UI child nodes to display content |
| **Comments** ||

## Control

| **Control** | |
|---|---|
| **Description** | Base node for user interface elements and layouts. |
| **Requires** | N/A |
| **Comments** | |

## Label

| **Label** | |
|---|---|
| **Description** | Displays text in the interface. |
| **Requires** | Text to display |
| **Comments** | |

## Button

| **Button** | |
|---|---|
| **Description** | Clickable button that triggers an action |
| **Requires** | Signal connection inside the script that connects it |
| **Comments** | |

## TextureRect

| **TextureRect** | |
|---|---|
| **Description** | Displays an image  |
| **Requires** | Texture resource |
| **Comments** |  |

## AudioStreamPlayer

| **AudioStreamPlayer** | |
|---|---|
| **Description** | Plays audio|
| **Requires** | Audio stream resource |
| **Comments** | |

# Custom Components

## LevelSetup

| **LevelSetup** | |
|---|---|
| **Description** | Configures the orders, available ingredients, and score requirement for the current level. |
| **Requires** | Level configuration data<br>Level Manager |
| **Comments** | |

## PlayerMovement

| **PlayerMovement** | |
|---|---|
| **Description** | Reads WASD or arrows input and moves the player |
| **Requires** | CharacterBody3D<br>Input Map actions<br>Station Controller |
| **Comments** |  |

## PlayerInteraction

| **PlayerInteraction** | |
|---|---|
| **Description** | Detects the object or station selected by the player and requests an interaction. |
| **Requires** | Input handling<br>Object picking detection |
| **Comments** |  |

## StationInteraction

| **StationInteraction** | |
|---|---|
| **Description** |gets station and actions with it |
| **Requires** | Interactable station<br>Station Controller |
| **Comments** ||

## StationController

| **StationController** | |
|---|---|
| **Description** | Tracks the station and manages it. |
| **Requires** | Player<br>Station cameras<br>Station interface references |
| **Comments** | |

## OrderSelection

| **OrderSelection** | |
|---|---|
| **Description** | Displays available customer orders  |
| **Requires** | Order selection UI |
| **Comments** |  |

## OrderManager

| **OrderManager** | |
|---|---|
| **Description** | Stores order requirements and tracks active, completed, and expired orders. |
| **Requires** | Order data<br>Timer for each active order |
| **Comments** | |

## IngredientSelection

| **IngredientSelection** | |
|---|---|
| **Description** | Displays ingredient options and makes the selected ingredient available for placement. |
| **Requires** | Ingredient Container<br>Ingredient UI<br>Available ingredient data |
| **Comments** | |

## IngredientData

| **IngredientData** | |
|---|---|
| **Description** | Stores an ingredient's identity and properties. |
| **Requires** | Ingredient type or identifier |
| **Comments** |points assigned to different state. |

## DragAndDrop

| **DragAndDrop** | |
|---|---|
| **Description** | Lets the player right-click and drag food, then place it in a valid location. |
| **Requires** | Input handling<br>Camera3D<br>Selectable ingredient<br>Drop zone detection |
| **Comments** | |

## GrillManager

| **GrillManager** | |
|---|---|
| **Description** | Tracks the grill  |
| **Requires** | Grill Slot references |
| **Comments** |  |

## CookPatty

| **CookPatty** | |
|---|---|
| **Description** | Starts cooking a patty placed in a grill slot and updates its cooking progress. |
| **Requires** | Grill Slot<br>Timer<br>Burger Patty |
| **Comments** ||

## CookingState

| **CookingState** | |
|---|---|
| **Description** | Stores whether a patty is raw, cooking, cooked, burnt |
| **Requires** | Burger Patty<br>Cooking progress data |
| **Comments** |  |

## PrepManager

| **PrepManager** | |
|---|---|
| **Description** | Tracks the burger preparation spaces. |
| **Requires** | Burger Assembly Space references |
| **Comments** | |

## BurgerAssembly

| **BurgerAssembly** | |
|---|---|
| **Description** | Records the ingredients in a burger and positions them in a stack. |
| **Requires** | IngredientData<br>Placement positions |
| **Comments** |  |

## SubmitBurger

| **SubmitBurger** | |
|---|---|
| **Description** | Submits the burger on the serving tray for grading against a selected order. |
| **Requires** | Serving Tray<br>BurgerAssembly data<br>OrderManager<br>ScoreManager |
| **Comments** |  |

## ScoreManager

| **ScoreManager** | |
|---|---|
| **Description** | Calculates points based on order accuracy  |
| **Requires** | Order requirements<br>Submitted burger data |
| **Comments** |  |

## DiscardItem

| **DiscardItem** | |
|---|---|
| **Description** | remove burger placed in the trash. |
| **Requires** | Trash detection area<br>Discarded item reference |
| **Comments** |  |


## UpdateHUD

| **UpdateHUD** | |
|---|---|
| **Description** | Refreshes the orders, remaining time, and score. |
| **Requires** | Game UI<br>OrderManager<br>ScoreManager |
| **Comments** |  |

## HandleWin

| **HandleWin** | |
|---|---|
| **Description** | Handles level completion. |
| **Requires** | Order progress<br>Final score<br>Level score requirement<br>Scene Manager |
| **Comments** | Shows the win screen and makes the next level available when applicable. |

## HandleLose

| **HandleLose** | |
|---|---|
| **Description** | Handles level failure. |
| **Requires** | Level completion state<br>Final score<br>Level score requirement<br>Scene Manager |
| **Comments** | Shows the game over screen when the level ends below the required score. |

## PauseGame

| **PauseGame** | |
|---|---|
| **Description** | Pauses and resumes gameplay. |
| **Requires** | Pause Menu<br>Input handling |
| **Comments** | Gameplay and order timers pause together. Pause menu controls remain usable. |

## SettingsController

| **SettingsController** | |
|---|---|
| **Description** | Applies and saves settings selected by the player. |
| **Requires** | Settings UI<br>Audio settings |
| **Comments** | Controls music and sound effect volume. |

## MenuNavigation

| **MenuNavigation** | |
|---|---|
| **Description** | menu button selections. |
| **Requires** | Button signals<br>Scene Manager |
| **Comments** | Handles start, settings, retry, continue, return to menu, and quit actions  |

## ChangeScene

| **ChangeScene** | |
|---|---|
| **Description** | Loads the requested scene |
| **Requires** |scene path |
| **Comments** |  |

## ResultsDisplay

| **ResultsDisplay** | |
|---|---|
| **Description** | Displays the final score and whether the level was completed successfully. |
| **Requires** | Results UI<br>Final level result |
| **Comments** |  |

## MusicPlayback

| **MusicPlayback** | |
|---|---|
| **Description** | Selects and plays music state. |
| **Requires** | AudioStreamPlayer<br>Music resources |
| **Comments** |  |

## SoundEffects

| **SoundEffects** | |
|---|---|
| **Description** | Plays sound effects in response to gameplay events. |
| **Requires** | Audio players<br>Sound effect resources |
| **Comments** |  |
