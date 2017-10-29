__**Note: Many examples here has been made with the assumption the reader has permissions to access the pre-setup system, and that the reader has received necessary passwords and keys.**__

## Accessing the systems
This section is for accessing the pre-setup system, if you've setup a system on your own server, the accessing to that might be different.

If you have not yet added the provided key to your system, please follow this guide: LINK HERE TO GUIDE ON HOW TO ADD KEY.

##### Access the Hacker News Server
open up a terminal that support SSH of your choice. (We use git bash for windows). Type in the following:
```
ssh root@165.227.151.217
```
N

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

## Starting up the system
If the system is down, or component are down
- Do this:

## Restart
If you want to restart the system for some reason
- Do this:

## Install
If you want to install the system on other machines
- Do this: (For all components: Docker Containers, DB, RabbitMQ and website and more.