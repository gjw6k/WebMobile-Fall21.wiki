**Welcome to Web ICP6**

**Github Link:https://github.com/UMKC-APL-WebMobileProgramming/ICP6-gjw6k**

**Video Link:https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f5fd27f1-f67c-448e-90f0-adb7007e3de4**

In this ICP, we need to do 2 tasks

Introduction to routers, services, HTTP, and RESTful APIs in Angular. We will be using 2 APIs called Foursquare and EDAMAM in our application.

**Foursquare API**

Sign-up an account to use API (https://foursquare.com/developers/apps)

Use the client id and client secret for the API request that you make.


**EDAMAM API**

Sign-up an account to use API (https://developer.edamam.com/edamam-docs-recipe-api)

Use the App id and App Keys for the API request that you make.


**Use Recipe Search API**

To run application, navigate through source folder in command prompt and run ng-serve

Application will open browser to http://localhost:4200/ where you can view page


**Task 1**

1.Create another application in Angular using EDAMAM API to search and display recipes

2.UI displays recipes name, serving size, calories, diet type, and list of ingredients.


**Task 2**

1.Create an application in Angular using Foursquare API to display nearby restaurants

2.UI displays restaurant name, location and link to map.


**Screenshot**

**HTML Code**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP6/Documentation/htmlcode.png)

**Typescript Component**

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP6/Documentation/componentcode.png)

**Main Home Page**

Recipe Search page where you can enter the recipe and view it's content.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP6/Documentation/homepage.png)


Search without giving any specific place gives result of recipes only.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP6/Documentation/withoutcity.png)

Search for recipe along with location gives you results of recipes and restaurants where you can dine-in.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP6/Documentation/withcity.png)
 
If you click on map icon, you will be given direction to that location.

![](https://github.com/gjw6k/WebMobile-Fall21/blob/main/Fall21-Web/ICP6/Documentation/map.png)
