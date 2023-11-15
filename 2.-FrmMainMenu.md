# Purpose
The 'FrmMainMenu' form serves as the main menu screen fro the game. It includes buttons to start the game, access FAQs, Settings option and Exit the game.
# Key Components
## Play Button ('Play_Click')
* Starts the game by stopping background music, hiding the main menu, and opening the 'FrmStatsSelection`' form.
## Exit Button ('Exit_Click')
* Closes and exits the application when clicked this button.
## FAQ Button ('Faq_Click')
* Displays the 'FrmFAQ' form with frequently asked questions.
## Settings Button ('Settings_Click')
* Open the 'FrmSettings' form to adjust the volume and other game settings.
## SoundPlayer ('soundPlayer')
* Manages background sound using the 'System.Media.SoundPlayer' class.
## Form Initialization
* 'FrmMainMenu' constructor initializes the form and sets up the soundplayer.
* Handles the loading of necessary resources.

# Usage
Developers can Customize the main menu, add new features, or modify existing ones by understanding the functions triggered by various buttons.
