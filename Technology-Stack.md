**Table of Contents**
- [1. Overall](#1-overall)
- [2. Frontend Stack](#2-frontend-stack)
- [3. Backend Stack](#3-backend-stack)

# 1. Overall
The technology for the application can be seen in figure 5. The users are Information Design Students (Azevedo, 2018). The web application is accessible via the URL: https://hdm-study-administration.herokuapp.com/. Apart from that, the stored code, the project’s tasks, and the documentation can be found on this GitHub repository: https://github.com/johannesstroebele91/HdM_StudyAdministration/. The technology stack was separated into frontend and backend for making it easier to understand.

![image](https://user-images.githubusercontent.com/33202527/104625848-7f40c880-5695-11eb-9215-34d7c8acee5d.png)

# 2. Frontend Stack
The frontend consists of HTML5, CSS3, JavaScript, jQuery 3.5.1, Chart.js 2.9.3, and Bootstrap 4.5.0. For HTML5 there is practically no alternative, therefore it was used. Instead of CSS3, a CSS pre-processor such as SASS could be used. They would provide additional features such as variables, mathematical functions, or nesting (IONOS, 2018). However, due to the course requirements, the choice was CSS3.

For this application interactive elements (e. g. DOM manipulation, navigation, modal) are needed. JavaScript, TypeScript, Dart, or Elm provide such functionalities (Kharchenko, 2018). JavaScript was chosen for this project due to its high compatibility with most existing browsers, simple syntax and its ease of use for any purpose.

Coding all of these interactive elements and the needed HTML-elements and stylings from scratch is complex and time-consuming. Frontend UI libraries, such as Bootstrap, MDBootstrap, Skeleton, Bulma, or Materialize, provide a solution for this problem (Sagar, 2020). Bootstrap has many advantages. For example, responsive layouts can be created fast and easily (e. g. d-flex, grid). There is a large amount of prebuild components than can be used (e. g. modal, login, tabs). Many CSS styles are provided for making styling less time-consuming. The JavaScript libraries jQuery and Popper.js were used in the application as a necessary dependency for Bootstrap.

Lastly, the goal of this project was to visualize the complex data of students. Such data visualizations libraries, that work with JavaScript, are Chart.js, D3js, or Recharts (Saring, 2020). The popular Chart.js solution was chosen due to responsive charts, beautiful animations, and ease of use. D3js would have been also great but is overly complex and difficult to use for displaying basic student information.

# 3. Backend Stack
Node.js was used as a cross-platform runtime environment for the following reasons (MDN Web Docs, 2020). The Node HTTP package enables the creation of a simple web server. Further, Node.js makes it possible to write the backend in JavaScript. Finally, it supports the node package manager (NPM), which makes it easy to access and manage the packages needed for this project (e. g. Bootstrap, Express). Other options were Bower or yarn, but they have a higher complexity (Firebear Studio, 2015).

However, Node.js does not directly support serving static files, specify common web application settings like the port (needed for Heroku deployment), and separately handle requests at different URL paths. Web application frameworks for solving these challenges are Express.js, Meteor.js, and Socket.io among others (clever solution, 2020). Express was chosen due to its lightweight, popularity, and ease of use. 

Lastly, the application needs to be deployed for making it accessible via the Internet. Several free options exist such as Heroku, Netlify, or GitHub Pages. GitHub Pages would be the easiest solution but uses Jekyll as the middleware, which is written in Ruby. Netlify was tested but not chosen due to insufficient documentation for deploying Express applications. Therefore, Heroku was used (Heroku, 2020a).

Further, it can be connected with GitHub. This makes it easier to deploy code living on GitHub to apps that run on Heroku. With this connection, Heroku can automatically build and release applications (if the build is successful) (Heroku, 2020b). Due to previously explained easy integration with GitHub, the code was versioned with Git and stored on GitHub.
Git is a distributed version-control system for tracking changes in source code during the application development. Other systems are, for example, Mercurial or Bazaar (Wikipedia, 2020). Git was chosen due to its higher popularity, easy code changes tracking, and the many free providers that use it such as GitHub.

Several code storage providers, such as GitHub, Bitbucket, or GitLab exist today (Tower, 2020). GitLab is the best free solution for users that want to get the most functionalities for free. BitBucket is the best solution for larger teams that are willing to pay more for the best functionalities. GitHub was chosen because of the largest community, the great functionalities, and the best place to show coding projects as part of a software development portfolio to recruiters.