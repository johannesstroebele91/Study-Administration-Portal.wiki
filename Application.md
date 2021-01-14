**Table of Contents**
- [1. Website Access](#1-website-access)
- [2. Login Page](#2-login-page)
- [3. Dashboard Page](#3-dashboard-page)
- [4. Exams Page](#4-exams-page)
  * [4.1 Deregister Courses](#41-deregister-courses)
  * [4.2. Enroll in Courses](#42-enroll-in-courses)


# 1. Website Access
The different pages of the running web application are explained below. Only, the login, dashboard, and exams page were implemented due to the limited scope. The pages differ from the design mockup because improvements were made during the development. The web application can be accessed via the following link using the test email “admin@gmail.com” and test password “password”:

https://hdm-study-administration.herokuapp.com/ (needs to load)

# 2. Login Page
This is the landing page for the users. They can log in with their credentials as shown in the figures 13 and 14. The login section was created using the Bootstrap “Signin” template (Bootstrap, 2020e). It includes a basic form validation and redirects via the login function to the dashboard.

Additionally, the JavaScript login function checks if the correct credentials were inserted. For testing purposes, a test email “admin@gmail.com” and test password “password” is provided. The “remember me” checkbox as well as the page for “forgot username or password” was not in the scope.

![image](https://user-images.githubusercontent.com/33202527/104627843-d2b41600-5697-11eb-990e-6728ce363da8.png)

# 3. Dashboard Page
The dashboard shows the study progress of each student (figures 18 and 19). First, a Chart.js bar chart displays the student’s study progress for each of the four study areas. It is interactive, so users can, for example, filter for their completed ECTS. It is implemented by creating a canvas with an “id” in the HTML file:

![image](https://user-images.githubusercontent.com/33202527/104627943-ed868a80-5697-11eb-8851-3469f649c3d0.png)

![image](https://user-images.githubusercontent.com/33202527/104627980-fa0ae300-5697-11eb-9812-cf10388a2e72.png)

The bar chart is created in a separate JavaScript file, named “dashboard.js” (Chart.js, 2020). First, the chart is initialized using “getElementById”. A new chart is created using the “new Chart” statement as follows (e. g. data is injected with the data property):

![image](https://user-images.githubusercontent.com/33202527/104628072-17d84800-5698-11eb-84d2-90d44d9ff15c.png)

Apart from that, Bootstrap cards were used for the notifications. They are responsive and can be created easily using the Bootstrap cards template (Bootstrap, 2020a).

# 4. Exams Page
On this page, the users can view their registered courses, deregister, or enroll into new ones (shown in figure 20 and 21). Tabs enable the users to switch between register and deregister courses. They were implemented using the Bootstrap tabs template (Bootstrap, 2020g).

![image](https://user-images.githubusercontent.com/33202527/104628126-29215480-5698-11eb-988b-80e5d2194606.png)

Both pages also contain responsive tables, which are filled with mocked data. Several attempts were made to display the table rows vertically on mobile devices. However, responsive tables were implemented in the end based on a Bootstrap template (Bootstrap, 2020d) for the following reasons.

First, the display of sometimes over 50 courses vertically, would lead to users needing to scroll for a long time on mobile devices. Second, the suggested website of Christa van Gend was examined, but it helped only conceptually, not for coding (Jarosz, 2019).

Third, some of the drawbacks of the responsive tables can be negated as explained. Users are most interested in the first columns of the table. Therefore, mobile devices showing only the name, id, and ECTS without horizontal scroll are sufficient. 
Further, the responsive tables can be improved by making the scrollbar always visible (attention-getter for indicating that the table is horizontally scrollable). Lastly, the checkboxes were enlarged for making them easier to click on mobile devices.
 
## 4.1 Deregister Courses
In this tab, a user can deregister from enrolled courses during the registration period of the current semester (figure 20 and 21). This can be accomplished by selecting the courses and clicking on the “Deregister Selected Courses” button. The colors indicate which study area the course belongs to. The search field was only implemented as a dummy due to it being out of scope for this project.

The deregister button opens up a mocked modal for verifying that the selected courses were the correct ones (figures 22 and 23). It was implemented using the Bootstrap template for modals (Bootstrap, 2020b).

![image](https://user-images.githubusercontent.com/33202527/104628313-5ff76a80-5698-11eb-9978-d8efffcd6d3f.png)

## 4.2. Enroll in Courses
The “Enroll in Courses” tab, gives users the possibility to easily enrolling in courses (figure 24 and 25). The courses are listed per study area. All of the lists can be hidden using the respective hide buttons. The “Reset Tables” button enables setting the tables back to default. For registering courses, users need to click on the course’s checkbox and on “Enroll in Courses”. The search field is out of scope.

![image](https://user-images.githubusercontent.com/33202527/104628387-74d3fe00-5698-11eb-9603-7619064cb876.png)

A verification modal pops up if a user clicks on the “Enroll in Selected Courses”, as can be seen in figures 26 and 37. There, they can either accept or cancel their registration. The functionality for updating the courses was not in scope for this project.

![image](https://user-images.githubusercontent.com/33202527/104628426-84ebdd80-5698-11eb-9b4c-e60094612543.png)