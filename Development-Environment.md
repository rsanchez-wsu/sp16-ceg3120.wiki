This page documents how to configure your development environment.  The instructor uses the Eclipse IDE and so is best able to render assistance to students also using Eclipse.  However, students are welcome to use any development environment which suits their needs.  Popular alternatives include NetBeans and IntelliJ IDEA.  If you have experience with a particular development environment, please feel free to document it here so that your fellow collaborators can benefit from it.

During the course of the project we will be using a continuous integration tool called [Jenkins](http://jenkins-ci.org) to automatically build our code each time a push is made on any branch.  In order to maintain a high quality code base, the build executed by the continuous integration server will include [FindBugs](http://findbugs.sourceforge.net/) and [CheckStyle](http://eclipse-cs.sourceforge.net/).  If either of these tools identifies a defect, then the build will fail.  As a result, your own development environment should include these tools so that you can identify defects locally and correct them prior to pushing your code to GitHub.

# Eclipse

This section contains instructions for installing and configuring the Eclipse IDE with the appropriate plugins that will be used throughout the semester.

1. Install the Java Development Kit (JDK) for your platform
1. Download the latest [Eclipse installer](http://www.eclipse.org/downloads/) appropriate for your platform
1. Launch the Eclipse installer and choose the **Eclipse IDE for Java Developers** option
1. Once the installer completes, launch Eclipse
1. Choose _Help -> Eclipse Marketplace ..._ from the menu
1. Put **Apache IvyDE** in the _Find_ box and click _Go_
1. The **Apache IvyDE** result should be at or near the top; click its _Install_ button
1. Put **Data Tools Platform** in the _Find_ box and click _Go_
1. The **Eclipse DTP (Data Tools Platform) 1.12 Luna** result should be at or near the top; click its _Install_ button
1. Put **Check Style** in the _Find_ box and click _Go_
1. The **Checkstyle Plug-in 6.11.1** result should be at or near the top; click its _Install_ button
1. Put **FindBugs** in the _Find_ box and click _Go_
1. The **FindBugs Eclipse Plugin 3.0.1** result should be at or near the top; click its _Install_ button
1. Click the _Install Now_ button at the bottom of the marketplace window and continue until the plugins are installed and Eclipse restarts

To verify instillation of the plugins choose _Help -> Instillation Details_. It should look similar this:
![details](http://i.imgur.com/jgC8JYf.png)

You may find it more convenient to download the zip package instead of the installer. It can be useful to have a clean version of eclipse to keep installed plugins for different kinds of development, such as Android or Ceylon, separate. This is just a matter of preference. 
