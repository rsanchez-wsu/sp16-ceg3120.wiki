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
- We created a MySQL Database Server for testing
- We created a test database on the server
- We wrote a program that connects to a MySQL database and executes a SELECT ALL query
- We created an unstable branch for collaboration on works in progress

*What were going to do this coming week*
- Complete creating a class that encapsulates the MySQL driver
-- This makes it easier for others to use the code in their branches
- Create more driver classes for database connections
-- MS SQL, Oracle, etc...
- Create a generic GUI for the connection

## Milestone 2 

**Goals**
- Integrate the alias GUI from team 5 into our connector.
- Create more database connctors e.g. postgre, microsoft, oracle.
- Improve exsiting connectors.

*Milestone 2 Progress 02/03/2016*
- Implement the GUI (Not fully done)
- Added a postgre connector 
- Improved the MySQL code

## Milestone 3

**Goals**
- Integrate the already created GUI into team 2's GUI.
- add page that prints out a basic select statement.
- work on documentation for application.
- Be able to do basic statements (insert, select, delete).

## Milestone 4 Proposal
**Goals**  
- Merge with main GUI  
     - To do this we need to merge master into team-3 and team-5 into team-3-team-5 - This will mean conflicts to fix
- Finish the database connectors  
     - Need to test the MySQL code  
     - Will need to make a gui to do this (query builder)  
     - Add the ability to send statements to Derby and Postgre  
     - Need to finish the derby database connector  
- Make a query builder    
     - Will need to get the database connectors done  
- Do more documentation

**Query Builder Layout for Milestone 4**   
We will create a very basic GUI to run SQL statements in. Eventually this will be more advanced but for the basic layout I have posted an example below.
![querybuilderbasic](http://i.imgur.com/JFChPBQ.png?1)


## Milestone 5 Proposal

**Goals**

- Keep working on Query Builder
- Figure out a way to have text fields for input and output
- Error Checking
- Merge new GUI code into Dev Branch
- Test different ways to return ResultSet data to test fields

## Milestone 6 Proposal

**Goals**

- Still working on the Query Builder
- Way more exception checking
- Fully implement how ResultSet returns (probable do this with arraylists)

## Milestone 7 Proposal

**Goals**

- Implement Query Builder gui builder
- More exception checking
- Change ResultSet returns to return Jtables

## Milestone 8 Proposal

**Goals**

- We have the basic GUI, need to tidy up
- Continue exception checking
- Standardize the 3 different driver classes
- Commit to master

## Milestone 9 Proposal 

**Goals**

- Implement Drop table
- Improve autocomplete
- Improve code