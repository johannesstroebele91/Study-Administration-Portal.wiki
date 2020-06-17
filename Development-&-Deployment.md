
# 1. Initialization
1. GitHub repository for hosting files
2. Install npm package for dependencies:
   1. Express server: a Node.js web application framework that provides a robust set of features for web and mobile applications
   2. Netlify Lambda for serving functions locally and compile them
   3. Serverless HTTP takes express app and converts it to an executable file (lambda)
   4. Bootstrap frontend framework and library
6. Setup file for ignoring node modules, ... 
7. Setup netlify.toml file for deploying application
8. Create dist directory for deployment on Netlify
9. Create scr directory for code
10. Create api.js file in src directory for:
    1. Bringing in express and serverless-http package
    2. Creating a express app instance 
    3. Adding a handler function for enabling executable to run
    4. Setting up a router 
11. Adding start and build scripts to the package.json for running app locally and building it for production
12. The app can be run locally using "npm start" (open in browser http://localhost:9000/.netlify/functions/api)
13. The deployed app can be visited here: 