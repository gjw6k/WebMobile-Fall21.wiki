**Welcome to Web Programming ICP5**

**Github Classroom Link:https://github.com/UMKC-APL-WebMobileProgramming/ICP5-gjw6k**

**Video Link:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3e6d927a-bcd7-4bdc-9a87-adb000b1c806**

**In these we are given two tasks, i.ToDo list and ii. Countdown Timer**

****

**Task-1 To-do application:**

We have to develop a todo list application

**Task2: Count down timer:**

We have to develop a basic countdown timer application using Angular (not AngularJS)elements which are discussed and used in Use Case. The objective of the Countdown Timer is to provide a continuously decrementing display of the months, days, hours, minutes, and seconds to a user-entered event. 

If possible, combine both the To-do and Countdown Timer in a single application.

**Source Code:**

Initially, I have installed node.js and angular as mentioned then I have created a new project named ICP 5 and created a new component 'items' using the 'ng generator component ' and added the component created to the root using the selector of the component. I have combined both the applications and built them as a single application and below is the source code for it.


For the To-do application, we need to specify the task to be completed and the time to be completed in and we need to save the task. Then all these saved tasks will appear in an array of tasks. We can add any number of tasks or delete them using the selective options.


In the countdown, the timer task user enters a specific date, and then using the date function of the javascript we calculate the difference between the user-specified date and today's date and split the difference between these two days into days, hours, minutes, and seconds.


The app.component.html file contains the HTML for both the application and app.component.css contains the CSS. app.componen.ts is the typescript file that describes the behavior of the application. It contains functions for the operations performed in the application such as subNewItem, deleteItem, completeItem, getcountdown.

**Screenshots**

After running ng serve, if there is no error it will compile successfully.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/1.png)

**HTML code**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/2.png)

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/3.png)

**CSS Code**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/4.png)

**TypeScript Module**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/6.png)

**TypeScript Component**
![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/7.png)
![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/8.png)

**index.html file**
![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/9.png)

**Webpage with Todo list and Timer**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP5/Documentation/10.png)
