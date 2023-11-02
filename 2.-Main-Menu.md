## Class: **FrmMainMenu.cs**


## **Design Layout:** FrmMainMenu.Designer.cs

![Main Menu](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/blob/main/Project/Fall2020_CSC403_Project/data/raw%20images/Screenshot%202023-10-30%20144546.png)



## **Goal**
***
The goal is to design and implement a fully functional Main menu form and start the gameplay and add background music all over the game.


## **Steps**
***
1. Create a button that will trigger to begin the game.
2. Add a mouse-click event to the Play button to create an instance of frmLvl (game level).

3. Create a settings button to manage all gameplay settings.
4. Create a FAQ button for instructions and game queries.
5. Lastly, create an exit button with closing application functionality.


##  Background Music

***




## **Final Approach**
***

``` 

private void Play_Click(object sender, EventArgs e)
        {
            soundPlayer.Stop();
            this.Hide();
            FrmLevel1 Play = new FrmLevel1();
            Play.Show();
      
        }

      private void Exit_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }

        private void Faq_Click(object sender, EventArgs e)
        {
            FrmFAQ faq = new FrmFAQ();
            faq.Show();

        }

        private void Settings_Click(object sender, EventArgs e)
        {
            FrmSettings settings = new FrmSettings();
            settings.Show();
        }

