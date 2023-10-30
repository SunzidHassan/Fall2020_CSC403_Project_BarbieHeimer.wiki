# 

#### Bug fix: cleaning up dead enemies
If the enemy life goes to 0, they will clear if the player touches the dead enemies.
Here, if the player character touches the enemy character, it'll check the health of enemy character. If the health is 0, the enemy character will clear. Otherwise, it'll initiate fight.

#### Bug fix: Adding Death Screen
The death screen appears when the player health becomes 0. User can press retry to start the game again, go back to main menu, or just exit the game from this screen.

![DeathMenu](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/assets/82161033/412818b4-0546-40a2-b5bf-38f5cc4aad6c)

