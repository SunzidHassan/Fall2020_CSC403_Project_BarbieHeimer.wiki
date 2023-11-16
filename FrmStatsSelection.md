The FrmStatsSelection form provides players with the option to choose their character and customize their stats before entering the game. This documentation outlines the key components and functionalities of the form.
# Key Components
## SoundPlayer (soundPlayer):
* Manages background sound using the System.Media.SoundPlayer class.
* Plays the "ChooseCharacter.wav" sound in a loop.
## Player Instances (player1, player2, player3):
* Represents three different player characters with varying attributes.
* Used to customize the player's appearance and stats in the game.
## Difficulty Setting (difficultyHard):
* Boolean flag indicating whether the player has selected the "Hard" difficulty.
* Influences the maximum values and initial stats for health, strength, and time.
## Stat Constants (e.g., maxHealth, maxStrength, maxTime):
* Define the maximum values for health, strength, and time.
## Player Stat Configurations (Easy and Hard difficulty):
* Define initial stat values for each player character based on the selected difficulty.
## Event Handlers (picPlayer1_Click, picPlayer2_Click, picPlayer3_Click):
* Triggered when the player clicks on a character.
* Initiates the game with the selected character's appearance and stats.
## Update Timer (tmrStatSelectionBarUpdate):
* Periodically updates the displayed stat bars based on the selected difficulty.
## Difficulty Buttons (btnStatSelectEasy, btnStatSelectHard):
* Allow the player to toggle between Easy and Hard difficulty settings.
## Escape Key Handling (ProcessCmdKey):
* Overrides the default behavior for the Escape key to open the pause menu.
* Launches FrmPauseMenu and hides the current form.
# Usage
Developers can extend this form by customizing player attributes, adding new characters, or modifying difficulty settings. Understanding the event handlers and the timer update mechanism is essential for making adjustments to the stat selection process.

The form is designed to be a flexible entry point for players, allowing them to choose characters with different attributes, creating diverse gameplay experiences. Developers can leverage the provided structure to enhance the player's journey through the game.