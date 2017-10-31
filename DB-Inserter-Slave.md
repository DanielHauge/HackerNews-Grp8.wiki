# Database Inserter Slave
This section will explain the functions and purpose of this component  
## Function
The Inserters job is to consume all messages on the RabbitMQ channels that contains all currently received messages, this reduces the stress on the APIs that handle outside interaction, and allows the Message broker RabbitMQ to safe keep all messages before the inserter is able to process them, this ensures even if the messages can't be inserted into the database, the message is not lost due to the inserter being stuck, likewise this also ensures the messages safety if the inserter itself is down, meanwhile the API's confirms that they push the message to the rabbitMQs channels so any failure on that front will spark a response to the outside that the message didn't get through, the only way the message would be lost in this system is if the RabbitMQ server went down and got the data lost somehow.  
## The Program
the program is a visual C# console applikation that is run on a Ubuntu server, it contains the following classes
### Main "Program.cs"
the main contains logic that instantiate 2 different threads that handle the 2 different insertion cases, namely one for all stories and comments, and one for new users.  
### The RabbitMQ Manager "RabbitManager.cs"
the Manager is created with a static connection string to the SQL database, as we don't expect it's position to change, it contains 3 different functions, where starting with the heaviest of them.  
**ReceiveMessage**  
this function takes in a rabbitMQ channel name to direct it which channel it should listen to, after establishing a connection the RabbitMQ server, it listens for any messages in the specified channel, once it gets one, it deserializes the message into a jsonMessage, as this format that is expected we handle, it then checks if this is a story or a comment, and then proceed to handle the messages differently depending on the two states.  
If the Message is a story, it will look into the database and compare the username with those in the database, when it finds a match (as we expect people to be logged in to post) it will take the ID of that user, to connect the story with the correct users ID, then it processes the messages and hand it over to the **InsertMessage** function.
if the Message was a Comment instead, it would handle it similar although it's main difference is a full rundown if the message is a comment to a story or to a comment.  
**ReceiveUser**  
This function is very Identical to the other, although it doesn't need to check up on users as this is already done in the API layer, but it's separated from the other function as it doesn't receive a json like messages but a different message structure.  
**InsertMessage**  
This function simply takes in a sql query structured string from the other functions, and then connects to the database and attempts to execute the query.