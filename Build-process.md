See [[Understanding the System]] to know more about the system if things get a little confusing.

There is 4 subsystems which is being continiously developed. These are as follows:
- Hacker News Angular Website
- Go Core API
- Go Web API
- DB Inserter Slave
These are the ways in which the projects are being build.

The prerequisite for any of these builds are that the latest version of docker is installed.

### Hacker News Angular Website.
Angular is programmed with typescript which is a superset of javascript. Therefor we need to run and build the application with a runtime that can run javascript. We use Node.js for this. 

Additional prerequsite is that the latest version of Node.js is installed. in addition latest version of npm (npm usually comes with node.js).

To build the application manually with terminal:
- Open termnial of your choice (that can use node.js and npm env paths)
- Navigate to the applicationfolder with package.json and src folder.
- Rename the folder: Config_copy to Config
- run the following command: ```npm install``` - You might need to run this as administrator (sudo)
- run the following command: ```npm run build``` - You might need to run this as administrator (sudo)
Now, these 2 commands have done the following: Installed all dependencies that the application needs, and build the website to be ready for deploying. We will now use the Dockerfile in the project to build a dockerimage.

This Dockerfile, will create a dockerimage from an nginx server with default setup and put the build application into the nginx html folder for displaying the app.
- Now type in: ```docker build -t <dockerhub-username>/hnwebsite:latest .```
- ```docker login -u <dockerhub-username> -p <dockerhub-password>```
- ```docker push <dockerhub-username>/hnwebsite:latest```
Now we have build the application and encapsulated it into a docker container and pushed it to dockerhub for easy pulling and setup. To easily start this website see [[Systems Management]].

### Go Core API
To build the Go Core API do the following:
- Open Terminal of your choosing that can use docker
- Navigate to Go Core API project folder
- Type in the following: 
- ```docker build -t <dockerhub-username>/goapi:latest .``` (we are using the Dockerfile which is present in the projectfolder)
- ```docker login -u <dockerhub-username> -p <dockerhub-password>```
- ```docker push <dockerhub-username>/goapi:latest```
- ```docker logout```
Now we have build a docker container which can run the Go Core API. To easily start this container see [[Systems Management]].

### Go Web API
To build the Go Core API do the following:
- Open Terminal of your choosing that can use docker
- Navigate to Go Web API project folder
- Type in the following: 
- ```docker build -t <dockerhub-username>/gowebapi:latest .``` (we are using the Dockerfile which is present in the projectfolder)
- ```docker login -u <dockerhub-username> -p <dockerhub-password>```
- ```docker push <dockerhub-username>/gowebapi:latest```
- ```docker logout```
Now we have build a docker container which can run the Go Web API. To easily start this container see [[Systems Management]].

### DB Inserter Slave
To build the Go Core API do the following:
- Build/Publish the DB Inserter Slave. (We use visual studios 2017 CE)
- With termnial Navigate to the release or debug folder
- Put Dockerfile to this location (DB_Inserter_Slave\DB_Inserter_Slave\bin\Debug). (Dockerfile is included in the projectfolder).
- Type in the following: 
- ```docker build -t <dockerhub-username>/dbinsert:latest .``` (we are using the Dockerfile which is present in the projectfolder)
- ```docker login -u <dockerhub-username> -p <dockerhub-password>```
- ```docker push <dockerhub-username>/dbinsert:latest```
- ```docker logout```
Now we have build a docker container which can run the DB Inserter Slave. To easily start this container see [[Systems Management]].

## Jenkins setup
We have setup jenkins to do all this work automaticly, when we make changes to master branch on github project. We additonally deploy it automaticly on fixed servers. See [[Systems Management]] on how we roll out new versions/Containers by restarting the subsystems with the deployscript. 