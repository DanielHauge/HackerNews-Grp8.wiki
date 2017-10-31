The 2 go restfull api's are very similar in structure and how they have been build, since they do more or less the same. One has more functionality and one is more lightweight and robust.

For this documentation, it will mainly be about the Go web api, since it is the largest and go core doesn't have anything the go web api doesn't have.

---

## Go Files
Here is a short explaination of what the go files does in the application.
- Data.go
>- This is a simple file to store structs (data models). These structs can be used throughtout the application.
- GmailMailAPI.go. 
>- This is a handler that holds a method for sending emails (more specific sending password to users emailadress). Used by Handlers.go
- Handlers.go
>- This is a handler that holds all the methods which will be called when the api is getting called.
- Logger.go
>- This is a logging component that will log when the api is getting called.
- Main.go
>- This is the main method which is the start point when starting up the api. This Declares a router, database connection, rabbitmq connection and ques and starts the server to listen on port 9191.
- MySQLHandler.go
>- This is a handler that holds all the methods for getting and updating stuff in the database. Used by Handlers.go
- RabbitManager.go
>- This is a handler that holds all the methods for sending messages to rabbitmq server. Used by Handlers.go
- Router.go
>- This is a handler that holds a method which can create a router from the Handlers.go, logger.go, routes.go and will return a mux router to be used in a http.listenAndServe method in main.go
- Routes.go
>- This is a collection of routes which connect the specific route (/post) to a specific method from the handler.

Here is an overview:

![](https://github.com/DanielHauge/HackerNews-Grp8/blob/master/Documentation/GoOverview.png)

The methods in the Handlers are then using methods from MySQLHandler, RabbitManager, GmailMailAPI and Data to get the methods done. the Routes.go controll which methods from the handler should be run depending on the route (/post). The router.go takes the routes and uses it to create the mux router which the main.go then uses to run the api.