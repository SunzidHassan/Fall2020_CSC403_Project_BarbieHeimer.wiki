### **Design Layout**
***
![Volume Settings](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/blob/main/Project/Fall2020_CSC403_Project/data/VolumeUI.PNG)

![Settings](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/blob/main/Project/Fall2020_CSC403_Project/data/SettingsUI.PNG)

### **Goal**
***
The primary goal is to design and implement user interface to control audio options.

### **Methodology**
***
1. Creating two windows forms named 'FrmSettings' and 'FrmSettingsVolume'.
2. Implementing custom 'Volume_control' user control for adjusting volume values.
3. Implementing a time ('timer1') to display the current volume percentage.
4. Creating event handlers for the 'Play Music' and 'Stop Music' buttons for music playback controls.
5. Implementing event handler for 'Settings' and 'Main Menu' buttons in 'FrmSettingsVolume' and 'FrmSettings' respectively to return to settings and main menu.

 ### **Final Approach**
***
```
First of all, two windows forms were created named 'FrmSettings' and 'FrmSettingsVolume'. The following code establish the connection between 'FrmMainMenu' and 'FrmSettings':

private void Settings_Click(object sender, EventArgs e)
{
    FrmSettings settings = new FrmSettings();
    settings.Show();
}
In this code block, a static field 'Instance' was created in the 'FrmMainMenu' class to hold the reference to 'FrmMainMenu' that holds 'soundPlayer' initialization. This is because this instance can be used in other part.

public static FrmMainMenu Instance;
public System.Media.SoundPlayer soundPlayer = new System.Media.SoundPlayer();  

public FrmMainMenu()
{
    InitializeComponent();
    Instance = this;
    soundPlayer.SoundLocation = "barbenheimer.wav";
    soundPlayer.Play();
}

The following code establishes connection between 'FrmSettings' and 'FrmSettingsVolume' with 'FrmMainMenu.Instance' passed:

private void btn_volume_Click(object sender, EventArgs e)
{
    FrmSettingsVolume volume= new FrmSettingsVolume(FrmMainMenu.Instance);
    volume.Show();
}

The following code handles the visual representation of the volume control including bar, thumb, volume icon images. It provides graphical interface for audio volume adjustment. 

private void Volume_control_Paint(object sender, PaintEventArgs e)
{
    int start_point = 40;
    SolidBrush sb = new SolidBrush(Color.DimGray);
    for (int j = 0; j < (Max * ClientSize.Width / Max - 75) / gap; j++)
    {
        e.Graphics.FillRectangle(sb,new Rectangle(start_point,0,gap-5,ClientSize.Height));
        start_point += gap;
    }

    int buffer_point = 40;
    SolidBrush br = new SolidBrush(b_color);

    for (int i = 0; i < (pb_value * ClientSize.Width / Max - pb_value) / gap;i++)
    {
        e.Graphics.FillRectangle(br, new Rectangle(buffer_point, 0, gap - 2, ClientSize.Height));
        buffer_point += gap;
    }

    int thum_size = 25;
    SolidBrush thumb= new SolidBrush(Color.White);
    e.Graphics.FillRectangle(thumb,new Rectangle(buffer_point, 0, thum_size, ClientSize.Height));


    if (pb_value >= Min)
    {
        Image left_img = Properties.Resources.down_img;
        e.Graphics.DrawImage(left_img, 5, 0, ClientSize.Height, ClientSize.Height);
    }
    if(pb_value <= 50)
    {
        Image right_img = Properties.Resources.mid_img;
        e.Graphics.DrawImage(right_img, ClientSize.Width-35, 0, ClientSize.Height, ClientSize.Height);
    }
    if (pb_value <= Min)
    {
        Image left_img = Properties.Resources.mute_img;
        e.Graphics.DrawImage(left_img, 5, 0, ClientSize.Height, ClientSize.Height);
    }
    if (pb_value >= 50)
    {
        Image right_img = Properties.Resources.high_img;
        e.Graphics.DrawImage(right_img, ClientSize.Width - 35, 0, ClientSize.Height, ClientSize.Height);
    }

}

This code is for 'timer1' event to continuously update volume label with percentage:

private void timer1_Tick(object sender, EventArgs e)
{
    lbl_volume.Text="Volume : " + volume_control1.Value.ToString() + "%";
}

The following events handlers are for 'Play Music' and 'Stop Music' buttons. When 'Play Music' is clicked, background music is played. Contrary, when 'Stop Music' is clicked, background music is stopped. It gives users control over the audio experience.

private void btnMusicPlay_Click(object sender, EventArgs e)
{
    mainMenuForm.soundPlayer.Play();
}

private void btnMusicStop_Click(object sender, EventArgs e)
{
    mainMenuForm.soundPlayer.Stop();
}

The following two blocks of code implement the event handlers for 'Settings' and 'Main Menu' buttons in 'FrmSettingsVolume' and 'FrmSettings' respectively to return to settings and main menu.

private void gobacktosettings_Click(object sender, EventArgs e)
{
    this.Close();
}

private void gobacktomainmenu_Click(object sender, EventArgs e)
{
    this.Close();
}

There was an issue integrating game audio with volume control since the .NET framework doesn't allow to adjust its audio with volume control by default. Third party libraries were recommended to do so. Still, users can control music by 'Play Music' and 'Stop Music' buttons.