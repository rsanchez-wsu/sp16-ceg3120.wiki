Kenton Dover (kentondover) (spokesperson)    
Rhys Powell (sirelewop14)   
Bonnie Shields (bshield14)   
Honggan Choi (redkan)    
Todd Schock (rtschock)   
patrick donavan (sonicprime)

## Milestone 1 Proposal

* User Profile Selection/Login
* Front-end Authentication when the program launches
* Each profile will contain user preferences, history of connections and login attempts.
* All profile data stored in XML file
* Encrypted passwords (And maybe usernames too?)
* Password complexity restrictions
* Plan to develop the initial feature as a console interface
* Implement GUI if time allows for Milestone 1

## Milestone 1 Proposal (Revised)

* Database Authentication
* Feature which accepts user credentials and server address


**Milestone 1 Meeting Notes - 1/29/2016**

1. We need the ability to connect to a database
  1. Kenton created a dummy database
  2. Rhys set up database on server - login will be firstname for user and password
  3. Everyone will test to make sure they can connect to the database
2. Learn more about JDBC
  1. Read this link to learn more - https://docs.oracle.com/javase/tutorial/jdbc/basics/
3. Everyone will work on coding the login
  1. Rather than breaking this out, each one of us will work on coding the login process to connect to the database
  2. Will check each others progress and code to determine best implementation of login
4. Work on login process first and will go from there
  1. Meet next week to discuss progress - date and time TBD




**Milestone 1 Progress 02/03/2016**

*What we did last week*
1. We created a MySQL Database Server for testing
2. We created a test database on the server
3. We wrote a program that connects to a MySQL database and executes a SELECT ALL query
4. We created an unstable branch for collaboration on works in progress

*What were going to do this coming week*
1. Complete creating a class that encapsulates the MySQL driver
  a. This makes it easier for others to use the code in their branches
2. Create more driver classes for database connections
  a. MS SQL, Oracle, etc...
3. Create a generic GUI for the connection



