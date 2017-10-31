# Monitoring
this section will explain how to properly access the servers, and also how to monitor each service on said servers, so that problems can be correctly identified if needs be.

## Keys
In the handover process it's expected that you have received the keys so that your able to access the servers, in the event that this is not the case contact any of the project owners either personally or through the use of emails like hngroup8@gmail.com

## Servers
there are several servers currently running, they are as follows.
### API Server:
IP: http://165.227.151.217  
Port for Core API: 8787  
Port for Web API: 8989  
Port for Website: 8080  
We recommend testing the Core API using [Postman](https://www.getpostman.com/) as it allows you to do any http calls you would like to test, testing the website is easier as any web browser we've tested works with that, for any deeper use a terminal of your choice, and ssh into the ubuntu server, [needs further text]  
### RabbitMQ Server:
IP: http://138.197.186.82:15672/  
username: admin  
password: password  
We recommend simply accessing RabbitMQ using a web browser of your choice, login with the given username and password, and verify the different channels are functioning as expected, the current channels we actively use are "HNPost" and "HNUser".  
### Bugzilla Server:
IP: http://138.68.103.94/bugzilla/  
for general use see [Errors and issues](https://github.com/DanielHauge/HackerNews-Grp8/wiki/Errors-and-Issues) chapter in this wiki for additional information on the proper use of bugzilla, but for monitoring purpose checking with a web browser should easily show if the system is functional, or your could connect directly to the server using a terminal of your choice, [needs further text]  
### Hackernews Database:
IP: 46.101.103.163  
Port: 3306  
Username: admin
Password: hackernews8  
We recommend using [MySQL Workbench](https://www.mysql.com/products/workbench/) for easy access to the database content if you wish to bypass the core API, though we do ask that you keep this type of interaction to a minimum to avoid any human errors that could result in the database alteration or worse.  