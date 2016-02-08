This page will list instructions for loading sample code which will be reviewed in lecture into Eclipse.

## General instructions to import a project archive into Eclipse:

 - Download the desired zip file from the Pilot content section
 - Launch Eclipse
 - Select "File -> Import ..." from the menu
 - Open the "General" tree node, select "Existing Projects into Workspace" and click "Next"
 - Select the "archive file" radio button and browse to the location of the downloaded zip file
 - Click "Finish"
 - Now you can browse the project contents

## Monday, February 8, XML XPath:

Project archive file: **20160208_example_xml_xpath_eclipse.zip**

For example, to run the XPathTest application, expand the **example_xml_xpath** project tree node, then expand the **src** directory, followed by the _xpath_ package.  You should see the `XPathTester.java` source file.  Right-click on it and select "Run As->Java Application".  The application will launch momentarily.  Once the application has launched, select "File->Open" from the menu.  Browse to the location of your Eclipse project and select the `fontdialog.xml` file.  You should now see the application window fill with the parsed contents of the file.  You enter the XPath expression in the text field at the top of the window.  XPath expressions will be discussed in lecture.

## Monday, February 1, XML DOM Parsing:

Project archive file: **20160201_example_xml_dom_eclipse.zip**

To run the XML tree viewer, expand the **example_xml_dom** project tree node, then expand the **src** directory, followed by the _dom_ package.  You should see the `TreeViewer.java` source file.  Right-click on it and select "Run As->Java Application".  The application will launch momentarily.  Once the application has launched, select "File->Open" from the menu.  Browse to the location of your Eclipse project and select the `server.xml` file.  You should now see the application window fill with the parsed contents of the file.

Project archive file: **20160201_example_xml_validation_eclipse.zip**

To run the XML grid bag validator, expand the **example_xml_validation** project tree node, then expand the **src** directory, followed by the _read_ package.  You should see the `GridBagTest.java` source file (ignore the `GridBagPane.java` file for now as it doesn't have a main method and cannot be run as an application).  Right-click on it and select "Run As->Java Application".  The application will launch momentarily.  Once the application has launched, select one of the fontdialog XML files.  You should now see the application window fill with the GUI widgets specified in the selected XML file.

## Monday, January 25, JDBC:

Project archive file: **20160131_example_jdbc_eclipse.zip**

For example, to run the ViewDB application, expand the **example_jdbc** project tree node, then expand the **src** directory, followed by the _view_ package.  You should see the `ViewDB.java` source file.  Right-click on it and select "Run As->Java Application".  The application will launch momentarily.  You can do the same for each of the Java files in the _exec_, _query_, and _test_ packages.