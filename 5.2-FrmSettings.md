The `FrmSettings` form provides a user interface for accessing various settings related to the game. This documentation outlines the key components and functionalities of the form.

### Goal
The primary goal is to design and implement user interface to control audio options.

### Methodology
1. Creating two windows forms named 'FrmSettings' and 'FrmSettingsVolume'.
2. Implementing custom 'Volume_control' user control for adjusting volume values.
3. Implementing a time ('timer1') to display the current volume percentage.
4. Creating event handlers for the 'Play Music' and 'Stop Music' buttons for music playback controls.
5. Implementing event handler for 'Settings' and 'Main Menu' buttons in 'FrmSettingsVolume' and 'FrmSettings' respectively to return to settings and main menu.

# Key Components

## **Buttons (`gobacktomainmenu`, `btn_volume`):**
   - `gobacktomainmenu`: Go Back to Main Menu button. When clicked, it closes the settings form.
   - `btn_volume`: Volume button. When clicked, it opens a new instance of `FrmSettingsVolume` to allow the user to adjust volume settings.

## **Event Handlers (`gobacktomainmenu_Click`, `btn_volume_Click`):**
   - `gobacktomainmenu_Click`: Handles the functionality to close the settings form when the "Go Back to Main Menu" button is clicked.
   - `btn_volume_Click`: Handles the functionality to open the volume settings form (`FrmSettingsVolume`) when the "Volume" button is clicked.

## **Other Components (`FrmSettingsVolume`):**
   - `FrmSettingsVolume`: An associated form for adjusting volume settings.

# Usage

Developers can use the `FrmSettings` form as a centralized location for various game settings. Users can navigate through different settings options, and each setting may have its own associated form for customization.

The `FrmSettings` form serves as a hub for accessing and managing different aspects of the game's settings. Developers can extend this form by adding more buttons or integrating additional settings options based on the requirements of the game.

# Considerations

- Developers should ensure that the settings and their associated forms provide clear and intuitive options for the user.
- Navigation between different settings forms should be user-friendly.
- Consider implementing any necessary validation or constraints for the settings to ensure they are within acceptable ranges.

The `FrmSettings` form provides players with the ability to customize their gaming experience, and developers can expand on this foundation to incorporate more settings and features as needed for the game.


### **Design Layout**
***
![Settings](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/blob/main/Project/Fall2020_CSC403_Project/data/SettingsUI.PNG)

![Volume Settings](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/blob/main/Project/Fall2020_CSC403_Project/data/VolumeUI.PNG)


