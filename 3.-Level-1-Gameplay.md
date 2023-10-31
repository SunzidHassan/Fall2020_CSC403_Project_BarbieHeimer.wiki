# 3.1 Bug Fixes

## 3.1.1 Cleaning up dead enemies
If the enemy life goes to 0, they will clear if the player touches the dead enemies.
If the player character touches the enemy character, it'll check the health of enemy character. If the health is 0, the enemy character will clear. Otherwise, it'll initiate fight.

```
private void tmrPlayerMove_Tick(object sender, EventArgs e)
{

    // check collision with enemies
    if (HitAChar(player, enemyPoisonPacket))
    {
        if (enemyPoisonPacket.Health > 0)
        {
            Fight(enemyPoisonPacket);
        }
        else
        {
            Controls.Remove(picEnemyPoisonPacket);
            enemyPoisonPacket = null;
        }
    }
    
    else if (HitAChar(player, enemyCheeto))
    {
        if (enemyCheeto.Health > 0)
        {
            Fight(enemyCheeto);
        }
        else
        {
            Controls.Remove(picEnemyCheeto);
            enemyCheeto = null;
        }
    }
    if (HitAChar(player, bossKoolaid))
    {
        if (bossKoolaid.Health > 0)
        {
            Fight(bossKoolaid);
        }
        else
        {
            Controls.Remove(picBossKoolAid);
            bossKoolaid = null;
        }
    }
}
```

## 3.1.2 Adding Death Screen
The death screen appears when the player health becomes 0. User can press retry to start the game again, go back to main menu, or just exit the game from this screen.

![DeathMenu](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/assets/82161033/412818b4-0546-40a2-b5bf-38f5cc4aad6c)
```
// Code for player death check
private void tmrPlayerMove_Tick(object sender, EventArgs e)
{
    // move player
    player.Move();
    if (player.Health == 0)
    {
        // Close the current form (FrmLevel)
        this.Close();

        // Assuming your default form is named "FrmDefault"
        FrmDeath formDeath = new FrmDeath();
        formDeath.Show();
    }
}

```
```
// Code for the death screen form
public partial class FrmDeath : Form
{
    public FrmDeath()
    {
        InitializeComponent();
    }

    private void BtnMainMenu_Click(object sender, EventArgs e)
    {
        this.Close();
        FrmMainMenu mainMenu = new FrmMainMenu();
        mainMenu.Show();

    }

    private void BtnRetry_Click(object sender, EventArgs e)
    {
        this.Hide();
        FrmLevel1 Play = new FrmLevel1();
        Play.Show();
    }

    private void BtnExit_Click(object sender, EventArgs e)
    {
        Application.Exit();

    }
}
```

# 3.2 Feature updates

## 3.2.1 Bonus health
The player now gets 5 bonus health by clearing dead enemies.

```
// check collision with enemies
if (HitAChar(player, enemyPoisonPacket))
{
    if (enemyPoisonPacket.Health > 0)
    {
        Fight(enemyPoisonPacket);
    }
    else
    {
        Controls.Remove(picEnemyPoisonPacket);
        enemyPoisonPacket = null;
        player.AlterHealth(5);
        UpdateHeathText();
    }
}
```

## 3.2.2 Adding player health view
The player health can now be seen in a new label the Level1 form.

```
private void UpdateHeathText()
{
    playerHealth.Text = "Player Health: " + player.Health.ToString();
}

```
A new timer updates the player health label every 10 milliseconds.
```
private void timer1_Tick(object sender, EventArgs e)
{
    UpdateHeathText();
}

```
## 3.2.3 Finishing the game level
If the player clears the final boss and reaches the finish flag, the game will end. A congratulations form will be displayed, and a victory music will be played.

![Congratulations](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/assets/82161033/3420e3f0-299e-421c-83c6-f00cd78d62b1)

```
public partial class FrmLevel1Finish : Form
{
    System.Media.SoundPlayer soundPlayer = new System.Media.SoundPlayer();
    public FrmLevel1Finish()
    {
        InitializeComponent();
        soundPlayer.SoundLocation = "Level1FinishClap.wav";
        soundPlayer.Play();
    }

    private void BtnLevel1FinishMainMenu_Click(object sender, EventArgs e)
    {
        this.Close();
        FrmMainMenu mainMenu = new FrmMainMenu();
        mainMenu.Show();
    }

    private void BtnLevel1FinishExit_Click(object sender, EventArgs e)
    {
        Application.Exit();
    }
}

```
