### **Design Layout**
***

![User FAQ](https://github.com/SunzidHassan/Fall2020_CSC403_Project_BarbieHeimer/blob/main/Project/Fall2020_CSC403_Project/data/FaqUI.PNG)

## **Goal**
***
The primary goal is to design and implement an user friendly FAQ interface including displaying FAQs and toggling answers.

## **Methodology**
***
1. To create and initialize 'FrmFAQ' with questions and answers.
2. To define click events for questions and implement the corresponding toggle answer visibility.
3. To implement a "Home" button to return to the Main Menu.
4. To create an instance of 'FrmFAQ' in Main Menu

## **Final Approach**
***
This is constructor which initializes the FrmFAQ form. In the form properties, the visibility for answers are set to false initially.

`public FrmFAQ()
{
    InitializeComponent();
}`


This is event handler for first question. When the user clicks on the question, this method toggles the visibility of the corresponding answer. Same method was applied for all the questions and answers. 

`private void Qone_Click(object sender, EventArgs e)
{
    Aone.Visible = !Aone.Visible;
   
}`


This manages the 'Home' button click event. It closes the form when clicked and creates a new instance of 'FrmMainMenu'.
private void button1_Click(object sender, EventArgs e)

`{
    this.Close();
    FrmMainMenu mainMenuForm = new FrmMainMenu();
}`

In addition, the properties including background, font, size etc. was changed to make the 'FrmFAQ' window attractive and coherent.
