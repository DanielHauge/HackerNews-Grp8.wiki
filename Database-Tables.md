# Database Tables
This section will explain the current tables we have in our database  

![](https://github.com/DanielHauge/HackerNews-Grp8/blob/master/Documentation/Database%20Table%20Design.png)  

## Summary
The database contains 3 different tables to satisfy the project requirements, note it was possible to merge the Comment and Thread table togther however for our own interest at the time we choose to have them separated to make it easier to navigate in the database, and also make it easier to manage the data on the component side, the last table contains the users which contains any relevant information for them.  

### Thread
The Thread structure somewhat mirrors the data from the Simulated user program, so for the title we have it set as Name in the table, however it's directly correlate to the simulated user messages "post_text", this does mean that a thread can't be created with a sub text from the title, but the simulated user doesn't do it differently, it's also limited to 500 varchars.  
The UserID is used to link the User that created the thread with the thread as a foreign key, this allows us to reference which user created what thread, and the simulated user message "username" applies here.  
Time isn't part of the Simulated user message, but we mark down the time the message was processed in the system, this allows us to know when different threads was created.  
Han_ID comes from the simulated user, which is from the simulated user message "hanesst_id" which it uses to check which messages got through and which messages didn't, this value is empty on threads created using the web interface.  
Post_URL contains the link that the thread redirects too, it comes from the simulated user messages "post_url", and is also used from the web interface, it's currently limited to 1000 varchars.  
Karma is a local value from our end, as it's not from the simulated user message, it's currently not linked with the User tables Karma, but it's intended that the User Tables Karma is the total of all threads and messages Karma that the UserID is correlated with.  

### Comment
There are a few deviations in the comment table compared to the thread table but they both use the same simulated user messages structure in the overall system.  
ThreadID is the foreign key that links the comment with a thread, as there can be no comment without a thread, it should be noted that we use this for the web interface created comments, as the simulated users uses the Han_ID and PostParent for their own specific logic.  
Name is used for the content of the comment, so in simulated user message terms it's the "post_text" value, it's restricted to 5000 varchars at the moment.  
UserID links the respective user to the comment like how it does in the thread, likewise are Karma. Time and Han_ID used similar to the thread.  
PostParent is the simulated user programs way of assigning comments to threads, as this value is either -1 which stands for the messages being a thread, and <= 0 are defined as comments directed at the threads.  

### User
Our user table contains the Karma value which is suppose to be linked an automatically updated by all threads and comments Karma value that is linked with the Users primary key.  
Name which stands for username and Password are both limited to 20 varchars, to minimize the size of that table, the Email is extended to 80 as there are possible outcomes where the email is directly linked with peoples full name and company extensions.