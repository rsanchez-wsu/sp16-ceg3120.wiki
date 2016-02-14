Windows:
* ant download http://apache.mirrors.ionfish.org//ant/binaries/apache-ant-1.9.6-bin.zip
* (Helpful environment variable editor http://www.rapidee.com/en/download)
* Set `ANT_HOME` to the "apache-ant-1.9.6" directory.  add "C:\......\apache-ant-1.9.6\bin"  to your `PATH` variable.
* (might need to run  ant -f fetch.xml -Ddest=system from the "apache-ant-1.9.6" directory)
* You may want to restart after changing environment variables (because Windows is dumb).
* ivy download http://apache.cs.utah.edu//ant/ivy/2.4.0/apache-ivy-2.4.0-bin.zip
* copy "ivy-2.4.0.jar" to "apache-ant-1.9.6\lib\"

May be required (but shouldn't?):
* download checkstyle  http://sourceforge.net/projects/checkstyle/files/checkstyle/6.15/checkstyle-6.15-all.jar/download
* copy to ant lib
* Download FindBugs http://prdownloads.sourceforge.net/findbugs/findbugs-3.0.1.zip?download
* copy "findbugs-ant.jar" to ant lib

Running:
* Navigate to the project folder in windows explorer
* File -> Open Command prompt here
* Type `ant` and press enter

Useful to know:
* `cls` clears the console
* `ant > ant.log 2>&1` outputs to a file named "ant.log" instead of the console.

Do not push to a stable branch if you don't see "BUILD SUCCESSFUL".