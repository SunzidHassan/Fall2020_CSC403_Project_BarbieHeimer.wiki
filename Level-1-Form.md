## FrmLevel1New

The `FrmLevel1New` form represents the game's first level. This documentation outlines the key components and functionalities of the form.

# Key Components

## **Player (`player`):**
   - An instance of the `Player` class represents the player character in the game. It includes attributes such as health, strength, and score.

## **Enemies (`enemyRockMonster1`, `enemyScissorMonster1`, `enemyPaperMonster1`, `enemyFinalBoss`):**
   - Instances of the `Enemy` class represent different enemies in the level. Each enemy has its own characteristics, including health, position, and image.

## **Collectables (`potion`, `medkit`, `skill`):**
   - Instances of the `Enemy` class representing collectable items that the player can interact with. These items include a potion, a medkit, and a skill.

## **Walls (`wall`):**
   - An array of `Character` instances representing walls in the level. These walls restrict the player's movement.

## **Lava (`lava`):**
   - An array of `Character` instances representing lava in the level. Colliding with lava results in a penalty for the player.

## **Bottom Lava (`bottomLava`):**
   - An array of `Character` instances representing lava at the bottom of the screen. Colliding with bottom lava results in a penalty for the player.

## **Lava Circles (`lavaCircle`):**
   - An array of `Character` instances representing moving lava circles. Colliding with these circles results in a penalty for the player.

## **Sound Player (`soundPlayer`):**
   - An instance of the `SoundPlayer` class is used to play the background music (`level1`) during the level.

## **Timer (`tmrPlayerMove`, `lavaMoveTimer1`, `lavaMoveTimer2`, `scoreTimer`, `tmrUpdateScoreBars`):**
   - Timers are used to control various aspects of the game, including player movement, lava movement, score updates, and score bar animations.

## Battle Form (`frmBattle`):
- An instance of the `FrmBattle` form is created to handle battles between the player and enemies.

## Score Bars (`lblPlayerHealthFull`, `lblPlayerAttackFull`, `lblPlayerTimeFull`, `lblPlayerScoreFull`):
- Labels representing dynamic score bars that reflect the player's health, attack strength, remaining time, and score.

# Usage

- Developers can customize the level layout, enemy characteristics, and player attributes by modifying the properties and initialization code in the `FrmLevel1New_Load` method.

- The `FrmLevel1New_KeyDown` and `FrmLevel1New_KeyUp` methods handle player movement based on keyboard input.

- The `tmrPlayerMove_Tick` method is responsible for updating player and enemy positions, checking collisions, and triggering battles.

- Timers (`lavaMoveTimer1`, `lavaMoveTimer2`, `scoreTimer`, `tmrUpdateScoreBars`) control various aspects of the level, including lava movement, score updates, and score bar animations.

- The `FrmLevel1New` form provides an interactive environment where the player can navigate, collect items, and engage in battles with enemies.

# Considerations

- Developers should ensure that the level design provides a balanced and engaging experience for players.

- Enemy characteristics, such as health and attack strength, should be carefully balanced to provide a fair challenge.

- The use of timers and event handlers should be optimized to maintain smooth gameplay.

- Sound effects and background music contribute to the overall gaming experience and should be chosen and implemented thoughtfully.

The `FrmLevel1New` form serves as the core component for the game's first level. Developers can leverage this form to create an immersive and challenging gaming environment by fine-tuning enemy behavior, item placement, and overall level design.