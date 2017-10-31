__**Note: Many examples here has been made with the assumption the reader has permissions to access the pre-setup system, and that the reader has received necessary passwords and keys.**__

## Accessing the systems
This section is for accessing the pre-setup system, if you've setup the system on your own server, the accessing to that might be different.

If you have not yet added the provided key to your system and don't know how to do it, please follow our guide: [[Add RSA Key to your SSH-Agent]] 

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
The current channels the systems are actively using is "HNPost" and "HNUser"
---

## Checking the system status
To check the status of one of the subsystem you can do the following:
##### MySQL database
- Acces the Database server with ssh.
- Type in the following:
```
systemctl status mysql.service
```
The output for up and running should be something like this:
```
 mysql.service - MySQL Community Server
   Loaded: loaded (/lib/systemd/system/mysql.service; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2017-10-24 06:05:37 UTC; 5 days ago
  Process: 10390 ExecStartPost=/usr/share/mysql/mysql-systemd-start post (code=exited, status=0/SUCCESS)
  Process: 10377 ExecStartPre=/usr/share/mysql/mysql-systemd-start pre (code=exited, status=0/SUCCESS)
 Main PID: 10389 (mysqld)
    Tasks: 43
   Memory: 349.5M
      CPU: 34min 59.727s
   CGroup: /system.slice/mysql.service
           └─10389 /usr/sbin/mysqld
```
You can then check if everything is up and running within the database by typing in as folowing:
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
docker ps
```
For up and running it should say something like this:
```
CONTAINER ID        IMAGE                          COMMAND                  CREATED             STATUS              PORTS                    NAMES
f2a54abef957        danielhauge/dbinsert           "/bin/sh -c 'mono ..."   31 minutes ago      Up 31 minutes                                frosty_thompson
62ea11aff9d2        danielhauge/hnwebsite:latest   "nginx -g 'daemon ..."   About an hour ago   Up About an hour    0.0.0.0:8080->80/tcp     quizzical_einstein
4b5bdc743548        danielhauge/gowebapi:latest    "/bin/sh -c 'go ru..."   About an hour ago   Up About an hour    0.0.0.0:9191->9191/tcp   gifted_noether
94cc376ace7a        danielhauge/goapi:latest       "/bin/sh -c 'go ru..."   About an hour ago   Up About an hour    0.0.0.0:8787->8787/tcp   sad_panini
```
**Note that other containers might be running aswell, but these 4 with these patterns are the ones to look for if they are running.**

---

## Starting up the system
If the system is down, or a single subsystem is down, you can manualy start up the system. (it is recommended to check the status before doing this)
##### MySQL database
- Access the database server by ssh.
- Type in the following:
```
systemctl start mysql.service
```

##### RabbitMQ
- Access the RabbitMQ server by ssh.
- Type in the following:
```
rabbitmqctl start_app
```

##### HackerNews Subsystems
- Access the Hackernews server by ssh.
You can start individual subsystems with the deploy script, it will additionally pull the latest version of the subsystem. By the following command:
```
./deploy2.sh latest danielhauge <Imagename> <Ports>
```
Here put in the name of the dockerimage and ports, the names and ports should be as below:
- DB Inserter Slave (**This specific container is recommended to not run with the deploy script.**)
>- Name: dbinsert
>- Ports: Doesn't matter, as long it doesn't conflict with any other ports.
- Hacker News Website
>- Name: hnwebsite
>- Ports: 8080:80
- Go Web API
>- Name: gowebapi
>- Ports: 9191:9191
- Go Core API
>- Name: goapi
>- Ports: 8787:8787

You can additionally start up a container with the following example:
```
docker run --rm -d -ti -p 8787:8787 danielhauge/goapi:latest
```

---

## Restart
If you want to restart the system for some reason you can do the following:
##### MySQL database
- Access the database server by ssh.
- Type in the following:
```
systemctl restart mysql.service
```

##### RabbitMQ
- Access the RabbitMQ server by ssh.
- Type in the following:
```
rabbitmqctl stop_app
rabbitmqctl start_app
```

##### HackerNews Subsystems
- Access the Hackernews server by ssh.
You can restart individual subsystems with the deploy script, it will additionally pull the latest version of the subsystem. Just like starting, By the following command:
```
./deploy2.sh latest danielhauge <Imagename> <Ports>
```
Here put in the name of the dockerimage and ports, the names and ports should be as below:
- DB Inserter Slave (**This specific container is recommended to not run with the deploy script.**)
>- Name: dbinsert
>- Ports: Doesn't matter, as long it doesn't conflict with any other ports.
- Hacker News Website
>- Name: hnwebsite
>- Ports: 8080:80
- Go Web API
>- Name: gowebapi
>- Ports: 9191:9191
- Go Core API
>- Name: goapi
>- Ports: 8787:8787

You can also manually stop and start by doing the following:
- Find the name of the specific container which you want to restart see Checking the system status for Hacker News Containers.
- Type in the following:
```
docker ps
docker stop <nameofdocker> Example: frosty_thompson
docker rm <nameofdocker> Example: frosty_thompson
```
- To start that specific container up again see Starting the system for Hacker News containers.

---

## Install
If you want to install the system on other machines. We will need to have 3 servers.
- One server for the database
- One for the RabbitMQ server
- One for the Hackernews components.

Note: You can essentially have all systems on one server, but is not advised. (Database and RabbitMQ wouldn't be that risky).

**__IMPORTANT!!!__**: If you want to install the system on another machine, it is recommended to look into [[Static References]]. Since there is a few references in the code that needs to be changed for it to work on different servers with different IP's and passwords.

##### Database Server
Installing MySQL on a server depends on what kind of server it is. We have used ubuntu 16.04. In the case you want to install it on a ubuntu 16.04 you can follow the article here: 
- [MySQL Install Tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-16-04)
- [Add users](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql)
- [Tutorial: Working with MySQL](https://www.digitalocean.com/community/tutorials/a-basic-mysql-tutorial)
We have used MySQL Workbench mostly for working with the database. [MySQL Workbench](https://www.mysql.com/products/workbench/)
- Now add the tables as seen in [[Database Tables]] in development documentation.

##### RabbitMQ
Installing RabbitMQ on a server depends on what kind of server it is. We have used ubuntu 16.04. In the case you want to install it on a ubuntu 16.04 you can follow the article here: 
- [Installing RabbitMQ](https://www.digitalocean.com/community/tutorials/how-to-install-and-manage-rabbitmq) or [Installing RabbitMQ Alternativ Link](https://www.rabbitmq.com/install-debian.html)
- You don't have to, but if you want to manage rabbitmq from browser see this [article](https://www.rabbitmq.com/management.html)

##### Hacker News Subsystems
Installing docker on a server depends on what kind of server it is. We have used ubuntu 16.04. In the case you want to install it on a ubuntu 16.04 you can follow the article here: 
- [Installing Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04)
- You can also ssh into the machine and run the following commands:
```
sudo apt-get update
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
apt-cache policy docker-engine
sudo apt-get install -y docker-engine		
sudo curl -o /usr/local/bin/docker-compose -L "https://github.com/docker/compose/releases/download/1.15.0/docker-compose-$(uname -s)-$(uname -m)"
sudo chmod +x /usr/local/bin/docker-compose

sudo usermod -aG docker $(whoami)
```
- Then you can start the systems (See Starting the system) Example: ```docker run --rm -d -ti -p 8787:8787 danielhauge/goapi:latest```
- If you want to use deployscript, you can run the following command.
```
wget -N https://raw.githubusercontent.com/DanielHauge/HackerNews-Grp8/master/Production/GoAPIWeb/deploy2.sh
chmod u+x deploy2.sh
```
- Or run the following
```
touch deploy2.sh
nano deploy2.sh
```
Then put this inside: 
```
#!/bin/bash

BUILD_NUMBER=$1
DOCKER_ID=$2
DOCKER_IMAGE=$3
DOCKER_PORTS=$4
docker stop `docker ps -a | grep ${DOCKER_ID}/${DOCKER_IMAGE} | awk '{print substr ($0, 0, 12)}'`
docker rm `docker ps -a | grep ${DOCKER_ID}/${DOCKER_IMAGE} | awk '{print substr ($0, 0, 12)}'`
docker pull ${DOCKER_ID}/${DOCKER_IMAGE}:${BUILD_NUMBER}
docker run -d -ti -p ${DOCKER_PORTS} ${DOCKER_ID}/${DOCKER_IMAGE}:${BUILD_NUMBER}
```
