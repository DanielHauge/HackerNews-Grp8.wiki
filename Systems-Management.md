__**Note: Many examples here has been made with the assumption the reader has permissions to access the pre-setup system, and that the reader has received necessary passwords and keys.**__

## Accessing the systems
This section is for accessing the pre-setup system, if you've setup a system on your own server, the accessing to that might be different.

If you have not yet added the provided key to your system, please follow this guide: LINK HERE TO GUIDE ON HOW TO ADD KEY.

##### Access the Hacker News Server
open up a terminal that support SSH of your choice. (We use git bash for windows). Type in the following:
```
ssh root@165.227.151.217
```

##### Access the MySQL Database Server
open up a terminal that support SSH of your choice. (We use git bash for windows). Type in the following:
```
ssh root@46.101.103.163
```
When you are connected to the server then type in:
```
mysql -u root -p
```
This will prompt for a password, type the db root password which was provided. Credentials#?

If you prefer to access the Database another way, you can. (we are using MySQL Workbench).
Simply create a connection with the following:
- Hostname: 46.101.103.163
- Port: 3306
- Username: Use the username which was provided. Crendentials#?
- Password: Use the password which was provided. Crendeitials#?


##### Access the RabbitMQ Server,
open up a terminal that support SSH of your choice. (We use git bash for windows). Type in the following:
```
ssh root@138.197.186.82
```

If you want to access RabbitMQ from the browser, Open a browser of your choice. go to: [http://138.197.186.82:15672/](http://138.197.186.82:15672)
- Username: Use the username which was provided. Crendentials#?
- Password: Use the password which was provided. Crendentials#?

## Checking the system status
To check the status of one of the subsystem you can do the following:
##### MySQL database
- Acces the Database server with ssh.
- Type in the following:
```
mysqladmin -u root -p status
```
The output for up and running should be something like this:
```
Uptime: 480288  Threads: 16  Questions: 77795  Slow queries: 0  Opens: 1253  Flu                                                            sh tables: 1  Open tables: 226  Queries per second avg: 0.161
```
##### RabbitMQ
- Acces the RabbitMQ server with ssh.
Type in the following
```
rabbitctml status
```
The output for up and running should be a long json blob with different informations about the rabbitmq server
it should say something like this: (Only beginning part of it)
```
Status of node rabbit@RabbitMQ
[{pid,2883},
 {running_applications,
     [{rabbitmq_management,"RabbitMQ Management Console","3.6.12"},
      {rabbitmq_web_dispatch,"RabbitMQ Web Dispatcher","3.6.12"},
      {amqp_client,"RabbitMQ AMQP Client","3.6.12"},
... and so on! ...
```

##### HackerNews subsystems
- Acces the Hackernews server with ssh.
- Type in the following
```
Docker ps
```
For up and running it should say something like this:
```
CONTAINER ID        IMAGE                          COMMAND                  CREATED             STATUS              PORTS                    NAMES
f2a54abef957        danielhauge/dbinsert           "/bin/sh -c 'mono ..."   31 minutes ago      Up 31 minutes                                frosty_thompson
62ea11aff9d2        danielhauge/hnwebsite:latest   "nginx -g 'daemon ..."   About an hour ago   Up About an hour    0.0.0.0:8080->80/tcp     quizzical_einstein
4b5bdc743548        danielhauge/gowebapi:latest    "/bin/sh -c 'go ru..."   About an hour ago   Up About an hour    0.0.0.0:9191->9191/tcp   gifted_noether
94cc376ace7a        danielhauge/goapi:latest       "/bin/sh -c 'go ru..."   About an hour ago   Up About an hour    0.0.0.0:8787->8787/tcp   sad_panini
5b873178c1b9        danielhauge/loanapi:latest     "/bin/sh -c 'go ru..."   4 days ago          Up 4 days           0.0.0.0:8989->8989/tcp   focused_babbage
```

## Starting up the system
If the system is down, or component are down
- Do this:

## Restart
If you want to restart the system for some reason
- Do this:

## Install
If you want to install the system on other machines
- Do this: (For all components: Docker Containers, DB, RabbitMQ and website and more.