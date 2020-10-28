# In class programming for Mobile
## Objective:
To Create a Pizza Ordering Application
* The main activity should look as below (make suitable changes for pizza ordering app!).
* Add two more options for the toppings.
* Create the 'ORDER' and 'SUMMARY' buttons beside to each other.
* When clicked on the 'SUMMARY' button, the summary should display in a new activity in a List View. When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen. When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed as follows
## Technologies Used:
1. Android Studio
2. GitHub Desktop
## Approach:
We have used Intent to change activity when the button is pressed on the customize page. This is the main page where user builds their pizza and all data is stored in string. And performed the calculation based on the inputs from user.

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson2/Documentation/1.PNG)

Displayed the summary based on the selection of topping checked out size of pizza, quantity and calculation based on the value.

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson2/Documentation/2.PNG)

Once the summary is generated it is forwarded to SummaryActivity.java and displayed there.

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson2/Documentation/4.PNG)

Finally after retrieving summary we placed order and called the mail functionality.

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson2/Documentation/3.PNG)

Please find the screens of our application.

### Home Screen:

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson2/Documentation/6.PNG)

### Building the Order:

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson2/Documentation/7.PNG)

### Sending the email with Summary:

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson2/Documentation/8.PNG)

![](https://github.com/LalithChandraAttaluri/WebMobile-2020Fall/blob/master/Mobile_Lesson2/Documentation/9.PNG)

