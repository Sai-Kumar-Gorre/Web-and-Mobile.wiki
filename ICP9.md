# Welcome to ICP9

My Pizza: Pizza ordering app

1.Understand the starter code given for ordering coffee and make a simple mobile application to order a pizza with the following requirements.

a.The main activity should look as below (make suitable changes for pizza ordering app!).

b.Add two more options for the toppings.

c.Create the 'ORDER' and 'SUMMARY' buttons beside to each other.

d.When clicked on 'SUMMARY' button, the summary should display in a new activity in a List Viewe.When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen

e.When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows

# Source Code:

* In this ICP we were asked to create a Pizza ordering application, where the application should contain two buttons 'order' and 'summary'. when we click on summary button it should redirect to another screen that contains customer's preferences in List view and a 'GO to order' button'.when we click on go to order button it should again redirect to main page of the application. When we click on order button an Email should be sent to the customer with all the customer preferences. 

* First i have created two Empty Activities and each activity consist of files with extensions .java and .xml

* Mainactivity.java, activity_main.xml is used for the welcome page activity, for order page and summary we have created another set of XML and java files OrderSummaryActivity.java and activity_order_summery.xml.

* In all the xml files we have used drag and drop for the required fields(like buttons, checkbox, customer name, radio buttons) into the layout that are to be displayed on the Mobile Application and aligned all the fields on the application.

* The welcome page  application consist of two user input fields for the user to enter the name and Email address. It also consists of choice of topping, can select number of pizza's needed.

* when the user doesnot provide the name of Email the application will throw an error to enter the Input. 

* Once the user enters the input and selects the toppings of their choice and clicks on summary, we have calculated the summary price for the order.

* We have also added a button to go back to the order and place the order. An Email confirmation will be sent to the Email provided by the customer in the main page.

### Main Page

The MainActivity.java has the logic and activity_main.xml has the UI for the main activity. Here we have used the drag and drop and the XML code to design the main Page. We have added the buttons, user input fields, check boxes etc.

The OrderSummaryActivity and main activity are added to the manifest so that intents can be used to switch between the activities and pass data between them. In the function, you use an explicit intent to switch to the summary activity and to send data from the input form and the getOrderSummaryMessage function to the summary page.
