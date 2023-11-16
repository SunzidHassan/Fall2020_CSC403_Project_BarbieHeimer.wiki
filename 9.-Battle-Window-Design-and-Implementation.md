## **Design Layout**
***

![FrmBattle](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/blob/main/Documentation/Images/Screenshot%20(3).png)

## **9.1 FrmLevel1New Integration with FrmBattle**
***
* Enemy Encounter: Detects enemy encounters within Level 1. Initiates battles using the Fight() method when the player encounters enemies.
* Battle Initiation (Fight Method): Invokes Fight(Player player, Enemy enemy, string enemyMessage) when enemies are encountered. Passes player, encountered enemy, and enemy-specific message details to FrmBattle for battle initiation.

## **9.2 FrmLevel2 Integration with FrmBattle**
***
* Enemy Encounter: Identical to FrmLevel1New, detects enemy encounters within Level 2. Utilizes the Fight() method to initiate battles upon encountering enemies.
* Battle Initiation (Fight Method): Similar to FrmLevel1New, calls Fight(Player player, Enemy enemy, string enemyMessage) to start battles. Sends player, encountered enemy, and enemy-specific message details to FrmBattle for battle setup.

## **9.3 FrmBattle Form**
***
* Fight Method Integration: Receives data via Fight(Player player, Enemy enemy, string enemyMessage) from FrmLevel forms. Initializes battle UI elements, health bars, and enemy-specific messages based on received information.
* Battle Setup: Utilizes the Fight(Player player, Enemy enemy, string enemyMessage) method from FrmLevel forms to set up battles. Displays battle interface, enemy-specific information, and manages combat interactions.