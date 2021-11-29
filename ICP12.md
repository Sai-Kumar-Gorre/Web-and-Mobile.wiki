# Welcome to ICP12

## SQLite:
1.Open the use case SQLite provided in the source code and understand how the control flows from source code to UI

2.Add the following functionality to the app:

•deleting employee or employer details

•Updating employee details

## Source Code

* The Employer activity consists of the fields like: Company Name, Description and Established date and the Employee activity consists of the fields like:Employee first name, Last name, DOB, Job Role, Joining Date and Company Name.

* The tasks of the ICP is to add the delete functionality to delete Employee and Employer details from the application and also update functionality to update the Employee details.

* For the EmployerActivity.java class, We have added the deleteFromDB()function to delete the records from the database.

* I have created an instance for the database, using the Where clause we have selected the record to be deleted and displayed a message after deleting the record.

* For the EmployeeActivity.java class,We have added UpdatetoDB() and deletefromDB() functions for deleting and updating the employee records.

* In the activity_employer.xml we have added the delete button and in the activity_employee.xml file we have added update and delete buttons.

* Home page of the application consists of Employee Activity and Employer Activity buttons. When we click on the Employer Activity button, we will be redirected to the Employer portal.

* Here we need to fill in the details, all the fields are mandatory. After filling all the fields, click on the save button to save the record to the database.

* The saved data can be viewed using the search button in a list view. When we click on the delete button the data will be deleted from the database and nothing will be displayed in the List view.

* We can update the fields with correct information and click on the update button.

Below are the the working Code screenshots.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture1.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture2.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture3.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture4.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture5.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture6.png)

## Output

Below are the screenshots of the output, We can see the employer and employee activity on the home page and the user lands into the appropriate forms when they click on these buttons and the user can fill the forms and save the records to the database and can see the saved records using the search button.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture7.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture8.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture9.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture10.png)

## Firebase:

1.Open the use case 'Firebase' provided in source code and understand how the control flows from source code to UI

2.Add  the following functionalities to the app:

•Log out

•Delete feature

## Source Code

* In the HomeActivity.java file we have added the functionality for Logout button. When clicked on the logout button we will get redirected from home page to sign in page.

* Below are the screenshots of the code where we have added the the logout and the delete feature to the application.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture11.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture12.png)

**Firebase**

Home Activity:

Below are the code screenshots of the HomeActivity class

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture13.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture14.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture15.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture16.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture17.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture18.png)

LoginActivity:

Below are the code screenshots of the LoginActivity:

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture19.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture20.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture21.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture22.png)

SignupActvity:

Below are the code screenshots of the SignupActvity:

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture23.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture24.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture25.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture26.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture27.png)

## Output

Below are the output screenshots of the application. The home page of the application consists of the  buttons 'signin' and 'signup'. Already registered users can directly login into the application using their credentials and new users need to click on the signup button here.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture28.png)

Once we click on the signup button, we will get redirected to the below page where we need to fill the fields like Firstname, Lastname, Email, and password. On clicking the camera button the user can add the profile picture and the user can select the pictures present in the Gallery or he can capture the one by by using the camera option.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture29.png)


Once we signup for the application we will be redirected to sign in page where we need to enter our Email and password used during the signup and then we need to click on the sign in button.We can use the 'forgot password' option to send necessary details for changing the password to the user.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture31.png)

Once we sign in into the application we can save our name and phone number.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP12/Picture30.png)
