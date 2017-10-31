There is a few places where we have used static references to make the system work. So in order to make the system work on every system, some code needs to be rewritten to take in arguments(ip, username, passwords) on runtime. Or for a quickfix you can edit all the static references.

Here is a rundown of all the static references:
- Go Web Api & Go Core API
>- in Main.go, it is connection to database with username, password and ip.
>- In main.go, it is connecting to rabbitmq with username, password and ip.
>- (Only Go Web API) In GmailMailAPI.go, it is using an email adress with password to send emails from. This can be changed.
- In DB Inserter Slave
>- In RabbitManger.cs, it is using connection informations to rabbitmq and Database
- In Angular app
>- In all services, it is consuming api's from a static IP.
