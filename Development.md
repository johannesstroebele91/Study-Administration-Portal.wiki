**Table of Contents**
- [1. Code Overview](#1-code-overview)
- [2. Frontend](#2-frontend)
  * [2.1. Overall page structure](#21-overall-page-structure)
  * [2.2. Components](#22-components)
  * [2.3. Responsive Layout](#23-responsive-layout)
- [3.    Backend](#3----backend)
  * [3.1. Express Configuration](#31-express-configuration)
  * [3.2. Starting the Node.js application](#32-starting-the-nodejs-application)
- [4. Deployment](#4-deployment)

# 1. Code Overview
A short explanation of each directory and important files of GitHub repository are listed below (https://github.com/johannesstroebele91/HdM_StudyAdministration): 

- bin: serves as a location where various startup scripts are defined for Express (the www file inside is an example to start the express app as a web server)

- dist: the compiled code/libraries meant for production

- node_modules: libraries and dependencies for packages, used by Node package manager

- public: files to build and develop the project (original source files), before being compiled into fewer files to dist/ directory

   - assets (a logo, icons, and avatar pictures)

   - components: HTML elements that were outsourced to either be reusable or prevent code cluttering

   - javascripts: JavaScript files for the dashboard (Chart.js bar chart code) and exams (hide and show certain elements)

   - pages: includes all of the application HTML pages

   - stylesheets: styling of the application

   - index.html: login page

- index.js: includes all of the JavaScript code used across the application (JavaScript code for inserting reusable components, login functionality, working links due to different routing with Express)

- app.js: main configuration file for the Express application to handle actions such as the HTTP server, routing, and serving of static files

- package.json: provides metadata of the project as well as handles the dependency management with Node package manager

- .gitignore: text file that tells Git which files or folders to ignore in a project

# 2. Frontend
This section includes an explanation of the responsive layout, the overall page structure, and the usage of reusable HTML components.

## 2.1. Overall page structure
Every page consists of a navigation (reusable), content (unique), and a footer (reusable). This enables a faster and easier creation of new pages. Further, the navigation bars and footers on every page can be changed easily in one place.
The usage of such reusable HTML components is shown in the next section.

## 2.2.	Components
Some HTML elements were outsourced for being reusable or prevent code cluttering. These elements were inserted into the respective HTML document using the jQuery from the index.js.
The footer is shown as an example. It was realized using a Bootstrap template (Bootstrap, 2020f). The pages “legal disclosure”, and “privacy policy” were not implemented due to the limited scope of the project.

The footer is shown as an example. It was realized using a Bootstrap template (Bootstrap, 2020f). The pages “legal disclosure”, and “privacy policy” were not implemented due to the limited scope of the project.

![image](https://user-images.githubusercontent.com/33202527/104627199-03e01680-5697-11eb-9fb8-8e86eb1c6cd8.png)

Another reusable component is the responsive navigation (figures 14 and 15). It was coded using the Bootstrap navigation template (Bootstrap, 2020c). The logic is the same, as stated in the footer example above.

![image](https://user-images.githubusercontent.com/33202527/104627266-18bcaa00-5697-11eb-8bc7-961f901808e9.png)

## 2.3. Responsive Layout
The responsive layout was achieved mostly by using Bootstrap (Sagar, 2020). So, users can view, register, and deregister exams not only on desktop but also on tablet and mobile devices. In most cases, the Bootstrap flex layout was adequate.
For example, the two elements of the following code snippet can be easily distributed horizontally using “d-flex justify-content-between” on the parent element.

![image](https://user-images.githubusercontent.com/33202527/104627335-31c55b00-5697-11eb-85a0-034e555112a2.png)

 
Occasionally, the normal Bootstrap grid layout was also used. For example, for the container of the main element. This sets a “max-width” at each responsive breakpoint.

![image](https://user-images.githubusercontent.com/33202527/104627346-3427b500-5697-11eb-80b3-b82fd7723402.png)

Lastly, if unique layout adaptions were needed, it was written in normal CSS, but the breakpoints were mostly taken from the official Bootstrap documentation 
(“min-width 576px, 768px, 992px”). This can be seen in the code snippet below.

![image](https://user-images.githubusercontent.com/33202527/104627354-37bb3c00-5697-11eb-8560-142f156e73ff.png)

# 3.	Backend
## 3.1. Express Configuration
The Express backend was configured using the app.js file (Soeters, 2014): First, the necessary “requires” were added. For example, the “require express” imports the Express framework. The “require path” is a core Node module for working with and handling paths of the application.

![image](https://user-images.githubusercontent.com/33202527/104627485-5f120900-5697-11eb-8301-19a89ff5e00a.png)

Afterwards, “app.use” tells the app to use the provided parameters. These can be a function or a path and a function. Here, “__dirname, 'public'” tells the application to use the “/public” directory where HTML pages, stylesheets, assets, and scripts are stored. The line “__dirname +'/public/pages',{index: false,extensions: ['html']}” tells Express to look for HTML files in the “pages” directory and remove “.html” at the end.

In order to use the libraries installed with npm, the “node_modules” directory needed to be accessible. The “'/scripts', express.static(__dirname + '/node_modules' )” enables to access the e. g. Bootstrap JavaScript file using “/scripts” in the “<scripts>”
HTML path.

![image](https://user-images.githubusercontent.com/33202527/104627545-7224d900-5697-11eb-9850-dfed28b27f99.png)

## 3.2. Starting the Node.js application
The application can be started by navigating into the public directory and executing the command “$ node app.js” or via npm “run” using the “scripts” property “start: node app.js” in the “package.json”.

# 4. Deployment
The code for this web application was developed, versioned, and managed using Git. A GitHub repository was used for storing the application code online.

Heroku is used for the deployment of the Node.js application, as stated before (Heroku, 2020a). First, the Heroku app needed to be connected with GitHub repository. This enables Heroku to automatically build and release if new changes are pushed to the GitHub master branch (Heroku, 2020b). Second, the application was deployed on the Linux containers of Heroku. Lastly, the web application will be accessible via the Internet, if the build was successful.