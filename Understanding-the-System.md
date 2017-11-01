# General overview of the product
the following images will be referenced in this page many times, as it gives a overview of the overall structure of the product. If you want to know more, check out the pages on section "Development documentation"

![](https://github.com/DanielHauge/HackerNews-Grp8/blob/master/Documentation/Systemoverview.png)

## The Frontend
the frontend of the system is the web browser, it allows for interaction between the user and backend system, it's made in Angular to allow a user friendly GUI, and also allows us to further develop it on features as we go along.

## The Backend
the Backend of the system is the two APIs and the DB Slave Inserter, these allows for interaction between the user and backend system, although the Core API is directly accessed from outside forces, we argue that since the interaction with the core API happens through a simulator program we can call these the frontend to the core API.
The reason for two different APIs is to reduce the load on the Core API, since we expect the simulator program that's used to simulate regular user interaction, will probably stress the system extensively, so to achieve optimal performance we developed the API in golang as it's a light language.
likewise it was mandatory to split the project up in more components, and separating the web API allowed for even lighter components, as we don't need duplicate functions in the API that handles the simulated users.
To reduce the load even further and also ensure messages getting saved, even if the database is down as this was a requirement, we implemented a Message broker using RabbitMQ "see The message broker section", and implemented a database inserter component, that attempts to insert the messages into the database as fast as possible, this frees up the APIs and allows them to handle all requests from the frontend without having to process these request directly in the mean time.

## The message broker
One of the product requirements where ensuring no messages would get lost, to do this we implemented a separate system that would be excluded from the main server, this reduces the odds of system failure on that end.
We use RabbitMQ as a message query system for the messages, this allows for verification of messages, and avoid having to wait on the insertion of the messages, which could slow down the front end APIs, if they had to wait for messages insertion before giving a verification to the end-user that the message was successfully received or not.
We also use a separate program called DB inserter slave, that consumes messages in the message channel as fast as it can, even if it's not fast enough to consume messages faster than the system receives them, we still insure the messages are saved before they are processed, which meets the requirement of no messages getting lost in the system.

## The Database
The database runs on another separate server using MySQL, this allows both the APIs and the DB inserter slave program to access the database using queries, this allows the APIs to retrieve data from it either to check it's status or to give the end-user the required information either to the simulated user or the web user.
Likewise the inserter slaves queries to insert data gets handled whenever the database has time for it, this does mean that there can be a delay from the messages being received before it can be retrieved, resulting in a desync between the end-user's response experience