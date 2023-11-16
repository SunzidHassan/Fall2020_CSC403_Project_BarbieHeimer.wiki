The `FrmPauseMenu` form is responsible for displaying the pause menu during gameplay. This documentation outlines the key components and functionalities of the form.

# Key Components

##  **Buttons (`Contnue`, `Exit`, `Faq`, `button2`, `btnMainMenu`, `NewGame`):**
   - `Contnue`: Continue button. When clicked, it closes the pause menu and resumes the gameplay.
   - `Exit`: Exit button. When clicked, it exits the application.
   - `Faq`: FAQ button. When clicked, it opens a new instance of `FrmFAQ` to display frequently asked questions.
   - `button2`: Settings button. When clicked, it opens a new instance of `FrmSettings` to allow the player to configure game settings.
   - `btnMainMenu`: Main Menu button. When clicked, it closes the pause menu and opens a new instance of `FrmMainMenu` to return to the main menu.
   - `NewGame`: New Game button. When clicked, it hides the pause menu, stops the sound player, and opens a new instance of `FrmStatsSelection` to start a new game.

## **Sound Player (`soundPlayer`):**
   - An instance of the `SoundPlayer` class is used to play a sound (`barbenheimer.wav`) when the pause menu is loaded.

## **Event Handlers (`Contnue_Click`, `Exit_Click`, `Faq_Click`, `button2_Click`, `btnMainMenu_Click`, `NewGame_Click`):**
   - `Contnue_Click`: Handles the continue functionality. It closes the pause menu and resumes the gameplay.
   - `Exit_Click`: Handles the exit functionality. It exits the application.
   - `Faq_Click`: Handles the FAQ functionality. It opens a new instance of `FrmFAQ` to display frequently asked questions.
   - `button2_Click`: Handles the settings functionality. It opens a new instance of `FrmSettings` to allow the player to configure game settings.
   - `btnMainMenu_Click`: Handles the main menu functionality. It closes the pause menu and opens a new instance of `FrmMainMenu` to return to the main menu.
   - `NewGame_Click`: Handles the new game functionality. It hides the pause menu, stops the sound player, and opens a new instance of `FrmStatsSelection` to start a new game.

# Usage

Developers can customize the appearance and behavior of the pause menu form by modifying the design elements in the form's design view. They can also extend the form's functionality by adding additional features or visual elements.

The `FrmPauseMenu` form provides essential options for the player to manage their game experience during gameplay. It allows the player to continue playing, access the FAQ section, adjust settings, return to the main menu, or start a new game.

# Considerations

- Developers should ensure that the buttons' labels and functionality are clear to the player.
- Visual elements, such as fonts and colors, can be customized to match the overall theme of the game.
- The sound effect played when the pause menu is loaded should enhance the player's awareness of the menu's appearance.

The `FrmPauseMenu` form serves as a convenient in-game menu, providing the player with options to manage their gameplay experience. Developers can use this form to enhance player engagement and provide necessary features for a seamless gaming experience.