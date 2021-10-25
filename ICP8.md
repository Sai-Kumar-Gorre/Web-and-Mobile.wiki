# Welcome to ICP8

## In Class Programming (ICP):

**Simple Login**

Create a basic login application

Understand the starter code given for text view, button view, and make a simple login application with the following requirements.

a.The main activity should look as below (make suitable changes for the login app!). 

b.Create the 'Login' button on the login screen

c.When clicked on the 'Login' button, the screen should navigate to the welcome screen if the login credentials are valid. Otherwise, the app should display an appropriate message to the user

d.Create the 'LOGOUT' button on the welcome screen

e. When clicked on the 'LOGOUT' button, the screen should navigate to the login screen Steps to follow:

**Source Code**

* In this ICP we are asked to create a android application for login page. For this first i have downloaded the JDK and android studio and did the necessary configuration.

* Then I have created and empty project, which provided me with the MainActivity and activity_main files, I have created activity_home and HomeActivity files. Using the activity_main.xml's design and code tabs I have designed the main screen layout with the message, user inputs for userID, password and the Login button. I have then used the activity_home to design the welcome message and the logout button.

* In the MainActivity.java file I have declared some variables and these variables are assigned with the values from id's in the activity_main.xml file

* I have declared two static variables username and password to hold the credentials entered by the user, and these credentials are compared to check whether they are correct or not, a counter is also added to restrict the number of invalid logins.

* I'm using a toggle which gets toggled when the user enters a correct credentials and redirects to the home page.

### Main(Login Page)

Below is the screenshot of activity_main.xml used for the Main page design. I have designed it using the drag and drop option and the XML code.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP8/documentation/Picture1.png)

Below is the Logic for the Main screen Layout, where we are comparing the credentials entered by the user with the original credentials and redirecting the user to the home screen if the credentials are matched else we are displaying the error message "The username and password combination is incorrect." for the Invalid credentials and the the message "Please enter a value for the username and password." for the empty credentials.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP8/documentation/Picture2.png)

### Home Page

Below is the screenshot of activity_home.xml where we have designed a welcome message and the logout button.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP8/documentation/Picture3.png)

Below is the screenshot of the code for the home screen logic where a welcome message & a logout button is displayed. When the user clicks on the logout button we are redirecting the user back to the main screen.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP8/documentation/Picture4.png)

**Output**

Firstly we have tried with the correct username and password and was able to log in, and when we clicked the logout button we are redirected to the main screen.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP8/documentation/Picture5.png)![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP8/documentation/Picture6.png)

Below is the screenshot when we have entered the wrong credentials, the application is giving an error message "The username and password combination is incorrect."

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP8/documentation/Picture7.png)

Below is the screenshot when we are trying to login with the empty credentials, the application is giving the error "Please enter a value for the username and password.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP8/documentation/Picture8.png)

