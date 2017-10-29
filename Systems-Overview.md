### Brief Description of Hacker News
The system Hacker News is an online web forum news site, which shares many similarities with the popular site Reddit. it allows users of the website to register themselves with an account and share stories and comment on other users stories. additionaly users can give karma to stories and comments that increase their priority on the site. This allows the users to show what content that contributes to the discussion they have interest in. In the case of Hacker News it's any discussion on hacking, programming or news regarding these activities in general, while taking away focus from disruptive or unwanted discussion.

### Functionality
The systems functionalities can be compressed into 8 basic functionalities which are:
- Create Account
- Login with account
- Submit Story
- Submit Comment
- View Threads and comments
- Recover Password
- Change Password
- Upvote Story or comment

### Basic Achitechture
The systems basic achitecture is as shown below:
- Note: This could look a lot different depending on setup. (You could put more Websites, web api's, DB inserter slaves up)
![](https://github.com/DanielHauge/HackerNews-Grp8/blob/master/Documentation/Systemoverview.png)

### Basic Explanation of subsystems
See Understanding the System for a further understanding of the system and it's subsystems.
- Website: This is a subsystem which consists of a docker image. This docker image consists of a linux that has a nginx server that runs the current version of the angular application. It's purpose is to be the front-end of the system and be the main platform which the users will interact.
- Web Api: This is a subsystem which consists of a docker image. This docker image consists of linux that has golang installed, that runs a Restfull api. It's purpose is to be the business logic and back-end of the system, it's main function is to be used by the website to deliver data for the website to display, and receive data and be responsible to process the data to prepare it for the database.
- DB Inserter slave: This is a subsystem which consists of a docker image. This docker image consists of an alphine system that has all neccesary .net binaries and monodevelop installed, it is running the DB Inserter Slave program. It's purpose is to process data and store it in the database.
- MySQL Database: This is a linux server that is running a MySQL database, it's purpose is to store data.
- RabbitMQ Server: this is a linux server that is running RabbitMQ, it's purpose is to integrate DB Inserter slave and web api. (it's hidden purpose is to have a safty net, so no data being sent will get lost if something goes wrong.)
- Simulator API: This is a subsystem which consists of a docker image. This docker image consists of a linux that has golang installed, that runs a Restfull API. This subsystem is very alike the web api, the main difference is. This API has far fewer calls and are the central peace for monitoring the system. It is expected only 1 instance of this subsystem is running. 