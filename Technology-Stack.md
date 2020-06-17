**Table of Contents**
- [1. Design Mockup Tools](#1-design-mockup-tools)
- [2. Version control systems](#2-version-control-systems)
- [3. Free Git hosting providers](#3-free-git-hosting-providers)
- [4. Package manager](#4-package-manager)
- [5. Software Architecture](#5-software-architecture)
  * [5.1. Frontend](#51-frontend)
  * [5.2. Backend](#52-backend)
  * [5.3. Data Foundation](#53-data-foundation)
  * [5.4. Deployment](#54-deployment)

# 1. Design Mockup Tools
_Balsamiq was choosen due to its ease of use and its many free components_ 
* Balsamiq
* Mockplus
* Wireframe.cc
* Sketch
* Figma

**Resource:** [5 Best Web UI Mockup Tools Free
](https://medium.com/@tristaljing/4-best-web-ui-mockup-tools-for-free-89a1513c3fcd)

# 2. Version control systems
Git will be used due to the reason written in this [wiki page](https://github.com/johannesstroebele91/GitHubUserDashboard/wiki/Technology-Stack/).

# 3. Free Git hosting providers
**GitHub** will be used due to the reason written in this [wiki page](https://github.com/johannesstroebele91/GitHubUserDashboard/wiki/Technology-Stack/).

# 4. Package manager
_The package manager npm was chosen due to its light-weight and ease of use_
* npm
* Bower
* yarn

**Resource:** [The Best JavaScript Package Managers](https://firebearstudio.com/blog/the-best-javascript-package-managers.html)

# 5. Software Architecture
## 5.1. Frontend
_The course required the use of HTML5, CSS3, JavaScript, and Bootstrap. Therefore they will be used. The advantage of Bootstrap is mainly that it enables the fast creation of responsive layouts, provides many prebuild components, and is easy to customize._

## 5.2. Backend
_Due to its lightweight and ease of use, the runtime environment Node.js and the backend web application framework Express.js was chosen. Netlify Lambda will be used for serving functions locally and compile them. Serverless HTTP takes the Express.js app and converts it to an executable file._
* Express.js
* Meteor.js
* Socket.io

**Resource:** [9 Best NodeJS Frameworks for Backend Development in 2020](https://clever-solution.com/blog/9-best-nodejs-frameworks-for-backend-development-in-2020) 

## 5.3. Data Foundation
_The required data for the exam lists will be mocked using a JSON-file due to the limited time remaining for this project_

## 5.4. Deployment
_Netlify was chosen due to technological familiarity in prior projects. The file "api.js" in src directory is for creating an Express application instance. Further, a handler function was added for enabling the executable to run. Also a router was set up. The start and build scripts were inserted into the package.json for running app locally and building it for production. Lastly, the application was deployed on the Netlify website._
The netlify.toml enables specifications for the deployment._
* Netlify
* GitHub Actions
* Surge

**Resource:** [Static web application deployment providers](https://gitlab.com/commonshost/core/-/issues/1) 