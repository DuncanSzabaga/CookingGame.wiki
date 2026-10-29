## Contents
[Visual Assets](#visual-assets)
1. [Player](#1-player)
2. [In-Maze Enemy](#2-in-maze-enemy)
3. [Above-Maze Enemy](#3-above-maze-enemy)
4. [Power-Up](#4-power-up)
5. [Wall Tile](#5-wall-tile)
6. [Floor Tile](#6-floor-tile)
7. [Main Menu Background](#7-main-menu-background)
8. [Game Over Background](#8-game-over-background)
9. [Settings Background](#9-settings-background)
10. [Pause Background](#10-pause-background)
11. [Level Background](#11-level-background)
12. [Win Screen Background](#12-win-screen-background)
13. [Lose Screen Background](#13-lose-screen-background)
14. [Font](#14-font)

[Audio Assets](#audio-assets)
1. [Main Theme](#1-main-theme)
2. [Level Theme](#2-level-theme)
3. [Game Over](#3-game-over)
4. [Win Theme](#4-win-theme)
5. [Power-Up](#5-power-up)
6. [Damage](#6-damage)
7. [Beat Level](#7-beat-level)
8. [Enemy Defeated](#8-enemy-defeated)
9. [Attack](#9-attack)
10. [Footsteps](#10-footsteps)


# Visual Assets

### 1. Player

| Player (Rat) (Animated) | |
| ---   | --- |
| Description | The player is a rat lost in the sewers looking for its stolen cheese. There are multiple animations for the rat, detailed below. |
| Format | PNG RBGA |
| Comments | Animations include: idle, walking-down, walking-up, walking-left, walking-right, attacking-down, attacking-up, attacking-left, attacking-right. It will be 32x32 resolution. |
| Concept Art | <img width="384" height="285" alt="IMG_1699" src="https://github.com/user-attachments/assets/14a855b6-2781-4063-980a-b440096b5893" /> |

### 2. In-Maze Enemy

| In-Maze Enemy (TBD) (Animated) |    |
| ---   | --- |
| Description | The enemy is an entity inside of the maze that tracks the player and attacks them. |
| Format | PNG RBGA |
| Comments | Animation include: walking-down, walking-up, walking-left, walking-right, attacking-down, attacking-up, attacking-left, attacking-right. It will be 32x32 resolution. | |
| Concept Art | <img width="390" height="192" alt="Untitled_Artwork (1)" src="https://github.com/user-attachments/assets/869f5430-a667-406a-b8aa-d1746f21f0c2" /> |



### 3. Above-Maze Enemy

| Above-Maze Enemy (Bat) (Animated) |    |
| ---   | --- |
| Description | The bat is an entity that flies above the maze at a random angle in a random direction. |
| Format | PNG RBGA |
| Comments | Animations include: Flap-up, Flap-down. It will be 32x32 resolution. |
| Concept Art | <img width="390" height="192" alt="Untitled_Artwork (2)" src="https://github.com/user-attachments/assets/0d7f19f5-aa05-47f6-a814-d79529783dde" /> |


### 4. Power-Up

| Power-up (Static) |    |
| ---   | --- |
| Description | Power-ups are found within the maze and when touched by the rat, the rat receives some kind of buff to its attack. |
| Format | PNG RBGA |
| Comments | May float up and down. It will be 32x32 resolution. |

### 5. Wall Tile

| Wall Tile (Static) |    |
| ---   | --- |
| Description | The wall tile is what makes up the walls of the maze. Players and enemies cannot walk through/over walls. |
| Format | PNG RBGA |
| Comments | It will be 32x32 resolution. |

### 6. Floor Tile

| Floor Tile (Static) |    |
| ---   | --- |
| Description | The floor tile is what makes up the floors of the maze. Players and enemies walk on the floor tiles. |
| Format | PNG RBGA |
| Comments | It will be 32x32 resolution. |

### 7. Main Menu Background

| Main Menu Bg (Animated) |    |
| ---   | --- |
| Description | This will be the background for the main menu. It features a sewer background with the rat, and button on top. |
| Format | PNG RBGA |
| Comments | It will need to be at least 1920 x 1080 resolution and animated in the Game Engine. |
| Concept Art |  |

### 8. Game Over Background

| Game Over Bg (Static) |    |
| ---   | --- |
| Description | This will be the background for the game over screen. |
| Format | PNG RBGA |
| Comments | N/A |

### 9. Settings Background

| Settings Bg (Static) |    |
| ---   | --- |
| Description | This will be the background for the settings screen. |
| Format | PNG RBGA |
| Comments | N/A |

### 10. Pause Background

| Pause Bg (Static) |    |
| ---   | --- |
| Description | This is the background of the pause menu. |
| Format | PNG RBGA |
| Comments | N/A |

### 11. Level Background

| Level Bg (Static) |    |
| ---   | --- |
| Description | This will be the background underneath the maze tiles. |
| Format | PNG RBGA |
| Comments | N/A |

### 12. Win Screen Background

| Win Screen Bg (Static) |    |
| ---   | --- |
| Description | This will be the background of the win screen. |
| Format | PNG RBGA |
| Comments | N/A |

### 13. Lose Screen Background

| Lose Screen Bg (Static) |    |
| ---   | --- |
| Description | This will be the background of the lose screen. |
| Format | PNG RBGA |
| Comments | N/A |

### 14. Font

| Font (Static) |    |
| ---   | --- |
| Description | This will be the standard font used throughout the game which will be provided by Godot. |
| Format | Font |
| Comments | N/A |

# Audio Assets

### 1. Main Theme

| Main Theme | |
| --- | --- |
| Description | This will be the music that plays during the main menu. |
| Type | Music |
| Format | MP3, 48.0 kHz, 24-bit, 192kbps |
| Comments | A simple loop that focus on a deep, repeating bassline |

### 2. Level Theme

| Level Theme | |
| --- | --- |
| Description | This will be the music that plays during the levels. |
| Type | Music |
| Format | MP3, 48.0 kHz, 24-bit, 192kbps |
| Comments | A fast-paced song to encourage the player to finish the level quickly |

### 3. Game Over

| Game Over | |
| --- | --- |
| Description | This will be the music that plays when you lose all 3 lives. |
| Type | Music |
| Format | MP3, 48.0 kHz, 24-bit, 192kbps |
| Comments | A short, defeated sounding fanfare |

### 4. Win Theme

| Win Theme | |
| --- | --- |
| Description | This will be the music that plays when you beat the game. |
| Type | Music |
| Format | MP3, 48.0 kHz, 24-bit, 192kbps |
| Comments | A quick loop with an over-the-top sound to make it feel grander |

### 5. Power-Up

| Power-Up | |
| --- | --- |
| Description | This will play when the player obtains a power-up. |
| Type | SFX |
| Format | MP3, 44.1 kHz, 24-bit, 128kbps |
| Comments | A quick and bright noise |

### 6. Damage

| Damage | |
| --- | --- |
| Description | This will play when the player takes damage. |
| Type | SFX |
| Format | MP3, 44.1 kHz, 24-bit, 128kbps |
| Comments | A quick, harsh noise |

### 7. Beat Level

| Beat Level | |
| --- | --- |
| Description | This will play when the player reaches the end of a level. |
| Type | SFX |
| Format | MP3, 44.1 kHz, 24-bit, 128kbps |
| Comments | Short and cheery sound |

### 8. Enemy Defeated

| Enemy Defeated | |
| --- | --- |
| Description | This will play when an enemy is defeated. |
| Type | SFX |
| Format | MP3, 44.1 kHz, 24-bit, 128kbps |
| Comments | A low, fizzling sound |

### 9. Attack

| Attack | |
| --- | --- |
| Description | This will play when the player uses an attack. |
| Type | SFX |
| Format | MP3, 44.1 kHz, 24-bit, 128kbps |
| Comments | Quick and sharp sound |

### 10. Footsteps

| Foot Steps | |
| --- | --- |
| Description | This will play every time the player moves tiles. |
| Type | SFX |
| Format | MP3, 44.1 kHz, 24-bit, 128kbps |
| Comments | A quiet, fast, solid sound |