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

