# In class programming for Mobile
## Objective:
Earthquake Info App: Displaying the recent earthquake information
Create a mobile application with the following requirements,
1.On clicking any item Earthquake, the user mustbe directed to the webpage of USGS which contains further information about the earthquake in the web browser.
2.Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xml to complete the functionality
API Used: https://earthquake.usgs.gov/fdsnws/event/1/
## Technologies used:
* Android Studio
* Github Desktop
## Approach:
Created the URL GET Request.

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson3/Documentation/3.PNG)

Open the connection and stored the data in stringBuilder later converted into string and stored in jsonResponse

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson3/Documentation/4.PNG)

Parsing the json string:
Fetched the values of mag,time,place and url

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson3/Documentation/5.PNG)

### EarthquakeActivity.java
API URL to fetch the request from USGS
Create a new intent to view the earthquake API using ActionView

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson3/Documentation/6.PNG)

### Android Manifest.xml
Added the internet permissions.

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson3/Documentation/7.PNG)

## Output:

Displaying the Earth Quake data near location.

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson3/Documentation/1.PNG)

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson3/Documentation/2.PNG)

