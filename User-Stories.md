Here we can begin to flesh out ideas from the [App Brainstorm & Ideas](https://github.com/rsanchez-wsu/sp16-ceg3120/wiki/App-Brainstorm-&-Ideas) page into user stories in order to more easily create milestones in the future.

### User Stories

#### Present user history view
As a user, when I choose the history view, I want to be presented with a window that allows me to see my most recent connections and searches. It should show me which connections and searches I have currently saved for later use and allow me to click on a search in order to view it. 

#### Backup/Restore/Convert entire databases

As a user, I want to be able to backup and restore databases that I am connected to.
I should be able to click on a menu item and be presented with a wizard that walks me though the process of exporting or importing an entire database.
Exporting: The wizard should ask for me to select a database to export, then ask me where I want to export that database to. It will then export the database as SQL files into a directory that is named after the database.
Importing: The import process should allow me to select a collection of SQL files to import as a new database.

#### A GUI that displays the database structure
As a user I want to be able to graphically see the layout of the databases I am connected to. I want to be able to click on a database and expand its contents in a tree structure to see its tables, and be able to select which table I want to look at the contents of.
	

#### A "Users" feature. Save different user profiles within the application, storing their preferred connections to different databases.
As a user I want to be able to have my preferences saved from my sessions. I should be able to load a profile that has my preferred connections and user history in it. This profile should be password protected. The user profile should include a set of permissions that the admins can alter, such as the ability to create, edit, or delete sections of the database.
	

#### SQL Code completion
As a user of the SQL query editor, I would like to be prompted with SQL completion suggestions as I am writing new queries.

#### SQL Query output window for query results
As a user executing SQL queries there should be a live log window showing me the steps in my queries as they are executed, as well as displaying output from the database server.

#### Advanced (filter) searches and search sort    
As a user, I want to be able to use a filter, or filters, to search for certain types of searches containing specific criteria and to be able to sort those, and other,  searches in ascending or descending order to make locating the exact search I need easier.    

#### Ability to remove saved searches
As a user, if I am able to save my searches, queries, and database connections, I want to be able to remove the saved items in case of mistakes or deprecation.

####App assistance
As a relatively new user of databases, it would be useful to have a tutorial on common SQL functionality and syntax, especially. It would have a list of useful commands, their uses with common mistakes, and a list of common tasks and possible approaches to solving them. Additionally, links to common help sites/forums would be helpful.

#### New User Walkthrough
As a first time user, I would like to have a walkthrough of the general layout of the GUI. It would also be helpful to highlight the various features available in the application.

### Administration   
As an administrator I want to be able to backup, restore, remove, create, update, delete entire tables, the ability to edit users and their permissions, and control user access with credentials. This would stop users from accidentally deleting a table since that would require special privileges.
In addition, I want to make database policies, communicate those policies to users, and enforce them. 
I would also as an administrator like to see an edit history of who made what changes to the different tables.

#### Custom Windows/Environment
As a user of multiple text and programming environments, I believe that the addition of a highly customization work environment would be a welcome option for users of multiple professions and experience. It would be reminiscent of various programming environments in that one can have the option of having specific tool windows open on the same window and be able to position, re-size, add, and remove multiple windows to better personalize the environment. It should remember these settings for each individual user.

#### Query List
As a user new to SQL, I would like the option to have the more used and common query commands to be placed in some tool bar or drop down list  so that I do not need to take a tutorial to do a simple query search. However, for more advanced SQL users who may write more complex queries, they may have the option of saving their query to the list.

### Search Exportation
As a user, I would like an easy way to gather my searches together and be able to export them as a .txt or other formats. This would make it easier for me to transport and share data from the searches as presentations or memos in a professional setting. 