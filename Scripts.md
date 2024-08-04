
# Key Scripts

## AudioManager

The script manages audio in the game by controlling sound effects and music transitions, ensuring that sound effects have slight variations in pitch and that music changes appropriately when a level is completed.

***

## BouncePad

The script makes the player character bounce up when they come into contact with the bounce pad and plays a bounce animation on the bouncer.

***

## CameraController

The script ensures that the camera follows the player while keeping its vertical position within specified bounds and creates a parallax effect by moving background layers at different speeds.

***

## Checkpoint

The script handles the activation of checkpoints when the player collides with them. It updates the checkpoint's appearance and informs the `CheckpointController` to manage other checkpoints and set the new spawn point. It also provides a method to reset the checkpoint's appearance.

***

## CheckpointController

The script manages checkpoint objects and their activation states, updates the player's spawn point when a new checkpoint is activated, and provides a singleton instance for global access to other scripts.

***

## DamagePlayer

The script detects when the player collides with the object and then applies damage to the player using the `PlayerHealthController` singleton instance.

***

## DestroyOverTime

The script sets a timer for how long the `GameObject` should exist, and then automatically destroys it after the specified `lifeTime` has expired.

***

## EnemyController

The script controls the enemy’s patrol behavior by moving between two points, flipping its sprite based on direction, and managing movement and wait times with random variations for more dynamic behavior.

***

## FlyingEnemyController

The script makes the flying enemy move between a series of waypoints, continuously looping through them. It also handles sprite flipping to ensure the enemy faces the correct direction based on its movement relative to the current waypoint.

***

## KillPlayer

The script detects when the player collides with the trigger area and then calls the `RespawnPlayer` method to respawn the player, typically used for handling scenarios like falling into a pit or hitting a deadly obstacle.

***

## LevelExit

The script detects when the player character enters a designated exit area and triggers the end-of-level sequence by calling the `EndLevel` method in the `LevelManager` singleton instance.

***

## LevelManager

The script handles player respawning, level completion, and scene transitions, coordinating with other game systems like audio management, UI updates, and player health.

***

## LSCameraController

The script keeps the camera following the player while in the Level Select Scene. It ensures that the camera's movement is restricted within defined horizontal and vertical limits.

***

## LSManager

This script positions the player at a saved location when the Level Select Scene starts and manages level loading with a delay and sound effect.

***

## LSPlayer

This script handles player movement between different map points in the Level Select Scene based on user input and manages level transitions when the player reaches certain points and presses the space button.

***

## MainMenu

This script provides functionality to start the game by loading a specified scene and to quit the game, with a debug log for editor testing.

***

## MapPoint

The script is designed to manage map points in a grid, including references to nearby points, identification of level points, and specifying the level to load.

***

## MovingPlatform

This script makes a platform move continuously between a set of points in a loop, adjusting its position based on the defined speed.

***

## PauseMenu

The script controls the pause menu functionality, allowing the game to be paused and resumed, and providing options to navigate to a level selection screen or the main menu.

***

## Pickup

This script manages the collection of pickups in the game, differentiating between emeralds and health items, and updates relevant game systems (such as player health, emerald count, UI, and audio) accordingly.

***

## PlayerController

This script controls player movement, jumping, and special effects like knockback and bouncing, while also managing animations and player input. It uses Unity's physics and animation systems to create responsive and dynamic player interactions.

***

## PlayerHealthController

This script handles player health management, invincibility effects, and interactions with moving platforms, ensuring the player responds correctly to damage and platform movement while maintaining a smooth gameplay experience.

***

## Stompbox

The `Stompbox` script handles the logic for defeating enemies when stomped on, including displaying effects, bouncing the player, and dropping collectibles. It also plays a sound effect to signify the enemy's defeat.

***

## Switch

This script allows a switch to toggle the state (active/inactive) of another game object (Door/Platform) and visually updates the switch's appearance once it has been used.

***

## UIController

This script handles the visual representation of the player's health and emerald count in the game's UI, ensuring that changes in health and emeralds are reflected in the user interface.

