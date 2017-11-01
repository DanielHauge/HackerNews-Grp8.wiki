# Angular Web Application

The Angular Web Application is built with Angular 4.
In our GitHub repository, everything that resides in the folder Angular contains the Web Application.
We used this tutorial on Tree House, https://teamtreehouse.com/library/angular-basics-2, to set up the foundation of the program:.
We also used this tutorial to set up how the router works: https://www.barbarianmeetscoding.com/blog/2016/03/28/getting-started-with-angular-2-step-by-step-4-routing/ 

## Maintaining 

Having node.js installed is a requirement to build the Angular Web Application

### We use Webpack to bundle the application:
Web pack is installed together with the modules:
https://github.com/webpack/webpack


### Start up the application for local development
- Node.js is required

Stand in the Angular folder:

``npm install``

This will download all the modules and dependencies used in the angular application.

``npm run serve`` 
Web pack will start up the application on localhost:8080
Open your preferred browser to see the result.


### Bundle the application for development

- Node.js is required

Stand in the Angular folder:

``npm install``

This will download all the modules and dependencies used in the angular application.

``npm run build`` 
Web pack will bundle the application. The folder wwwroot will contain all the files that can be deployed on the server.

**Possible Errors:**
- When running npm install to make sure you have the right permission to write to the folder.


## Angular folder structure
The folder of the Application you find following folders and files. This is a brief description of what they do:

**config_copy**
 - rename to config (these are individual config settings specific to the environment it's running in)

**src**
 - Contains angular files of the Application.

**node_modules**
 - Created when running ``npm install``. Contains modules or libraries that the application depends on.

**wwwroot**
 - This folder will be created when running ``npm run build`` (this command requires Angular CLI).

**package.json**
 - Contains references to all the modules/libraries. Here you can see which version we use. ``npm install`` this command uses this to download.

**webpack.config.js**
 - Used for the command ``npm run serve`` - that uses web pack to deploy locally to your machine when developing.


## Structure of the application:

The components that implement the features of the application is found in Angular\src\app.

https://angular.io/guide/architecture
**app.module.ts**
- modules our declaration and providers contain the components to handle the features of this app.
**app.routes.ts**
- Handles the URL path and routes to the right component.

The components are divided up into four areas:


#### In more details
**Angular/src/app/header**
- ``header.component``. Implements the menu.

**Angular/src/app/footer**
- ``footer.component``. The footer area but left empty in the current state of the application
**Angular/src/app/login**
- Responsible for all features handle user
- Login user
- Register user
- Recover password
- Update user information
**Angular/src/app/threads**
- Responsible for all features regarding threads
- Display list of threads
- View thread
- Comment on thread
- Submit thread

**Angular/src/app/header**
- the header area. Implements the menu.
**Angular/src/app/footer**
- the footer area but left empty in the current state of the application
**Angular/src/app/login**
- ``login.component`` Responsible for all features handling user login and register user. Handled in the same component with different forms.
- ``user-reset-password.component`` Responsible for features handling user to recover password
- ``user-update.component``  Responsible for features handling update user information. Right now user can only update the password.
**Angular/src/app/threads**
Responsible for all features regarding threads.
- ``thread-list.component`` Responsible for features handling display list of threads.
- ``thread-details.component`` Responsible for features handling display single thread where the user can view and post comments.
- ``thread-comment-form.component`` Responsible for features submitting comments.
- ``thread-submit.component`` Submit thread. Responsible for features submitting a thread.









 