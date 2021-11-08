# Welcome to ICP10

## Earthquake Info App:

Create a mobile application with the following requirements.

The main activity should be a list of earthquakes.

On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.

Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.java file and AndroidManifest.xml to complete the functionality.

## Summary:

In this ICP we are Developing an Earthquake ICP which has the list of earthquakes on the main page, the user can use the scroll option to go over the list of earthquakes. When one of the items in the earthquake list is clicked , the user will be redirected to the USGS website for more detailed information about the earthquake.

## Source Code:

* The information related to a single earthquake like the location, time, magnitude on richter scale, and URL are in the earthquake.java file.

* Then we have performed three TODO's in the QueryUtils.java file. 

      1) Created a URL from requestURL string then made a GET request to it.(url = new URL(requestUrl)

      2) We have performed the the read operation from the URL and stored the JSON response into the variable "jsonResponse", 

      3) Then this JOSN data is parsed into object to obtain the parameters of the earthquake like place, time, magnitude.

* We have performed the fourth(4) TODO in Earthquake_activity.java file by creating an intent to launch the new activity

* we have performed the fifth(5) TODO in the AndroidManifest.xml file to add the internet permissions.

Below is the screenshot of the Earthquake class describing the earthquake object

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture1.png)

EarthquakeActivity has a AsyncTask which makes the network call to the API to get the earthquake data and updates the user interface with the same data.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture2.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture3.png)

An adapter takes the data from the Earthquake list and converts each item into a view that is placed in the group view, which can be diplayed to the user.

![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture4.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture5.png)

### TODO - 1:
Below is the screenshot of the code change to make a new URL and make a request.
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture6.png)

### TODO - 2:
Below is the screenshot of the code change to read the data from URL connection and store it as a string
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture7.png)

### TODO - 3:
Below is the screenshot of the code change to parse the JSON Response obtained in TODO 2 to extract the values of magnitude, place, time, URL for every earthquake and returning a corresponding Earthquake object.
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture8.png)

### TODO - 4:
Below is the screenshot of the code change to create a new intent to view the earthquake URI and send the intent to launch a new activity.
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture9.png)

### TODO - 5:
Below is the screenshot of the code change to add the internet permissions.
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture10.png)

## OUTPUT: 

* Below are the screenshots of the output, We can see the Main screen Earthquake report of all the earthquakes with the data like the magnitude on the left side, place, date, time.

* When the user clicks on one of the earthquake list, he/she will be directed to the USGS website for more details.
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture11.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture12.png)
![](https://github.com/Sai-Kumar-Gorre/Web-and-Mobile/blob/main/ICP10/Documentation/Picture13.png)


 
    