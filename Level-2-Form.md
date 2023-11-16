## **Design Layout**
***

![FrmLevel2](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/blob/main/Documentation/Images/Screenshot%20(4).png)

## **8.1 Initialization and Setup:**
***
* Player and Enemies: Initialization and setup of player character and various enemies (bossKoolaid, enemyPoisonPacket, enemyCheeto). 
* Walls: Initialization of walls and their collision detection mechanisms.

## **8.2 Input Handling:**
***
* Keyboard Inputs: Handling keyboard inputs (Keys.Left, Keys.Right, Keys.Up, Keys.Down) for player movement.
* Escape Key Handling: Processing the Escape key to show a pause menu.

## **8.3 Collision Detection:**
***
* Wall Collisions: Checking collisions between the player character and walls, managing collision responses (toggling and moving objects were also named as Walls) 
* Enemy Collisions: Detecting collisions between the player and different enemy types, triggering battles or health alterations.

## **8.4 Game Mechanics:**
***
* Battle System: Initiating battles with enemies (Fight method) and handling battle outcomes. 
* Player Health and Score: Updating player health, score, and related UI elements based on interactions and game progress. 
* Time Management: Keeping track of game time (MaxTime) and ending the game if time runs out.

## **8.5 User Interface Updates:**
***
* Health Bars and Stats: Updating and managing health bars, attack stats, and time remaining. 
* Visual Elements: Showing or hiding certain game elements to make the game dynamic (e.g., picWall15, picWall16) based on conditions.

## **8.6 Timers and Events:**
***
* Timer Handling: Implementing timers for wall movements (tmrpicWall13_Tick, tmrpicWall17_Tick, etc.) and updating game elements periodically (tmrPlayerMove_Tick, scoreTimer_Tick). 
* Event-Based Actions: Executing actions based on timer events (e.g., changing wall positions, updating player stats).

## **8.7 Clean-Up and End Game:**
***
* End Game Conditions: Handling conditions for ending the game (e.g., player health reaching zero, time running out, final enemy killing).

## **8.8 Error Handling and Optimization:**
***
* Error Prevention: Implementing collision checks to prevent glitches or issues when moving through walls or encountering enemies. 
* Performance Optimization: Ensuring efficient execution of game elements and avoiding unnecessary resource consumption.

## **8.9 User Experience and Testing:**
***
* User Interface Improvements: Enhancing the user experience through UI updates and feedback.
* Testing and Debugging: Conducting thorough testing to identify and fix bugs or issues in the gameplay.


