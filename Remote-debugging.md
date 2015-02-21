This page explains how to configure the Liferay/Tomcat bundle and IntelliJ for remote debugging with JPDA (Java Platform Debugger Architecture).

# Configure Liferay/Tomcat bundle for remote debugging

1. Setting JPDA_OPTS

Create the file "setenv.sh" (or setenv.bat if on windows) if it does not exist already, have it in the CATALINA_HOME/bin directory, and add this to the content:

`export JPDA_OPTS="-agentlib:jdwp=transport=dt_socket,address=1043,server=y,suspend=n"`

What these settings basically do is to enable remote debugging and configure available options: specifying the communication protocol between the running application and the debugger, (ie transport=dt_socket) the port at which the remote application should debugged (ie address=1403). The server=y setting indicates that this JVM would be the one to be debugged while suspend=n is used to tell the JVM to execute right away and not wait for an attached debugger. If set to "y" then the application would be suspended and not run until a debugger is attached.

With this configuration in place, you can then start Tomcat via the command line arguments:

`$CATALINA_HOME/bin/catalina.sh jpda start`

# Configuring IntelliJ IDEA

With the remote JVM running the Tomcat started with the required start up arguments, the next thing to do is to configure the debugger in IntelliJ IDEA.

1. Click on Run ➝ Edit Configuration. The Edit Configuration... settings dialog box pops up.

2. Click on the + button on the top left ➝ Tomcat Server ➝ Remote.

Next is to fill in the required settings:

3. On the Server tab, specify the host details and the port the remote Tomcat is running on.

4. Then switch to the Startup/Connection tab, where you would specify the details of the remote JVM needed to be debugged from intellij IDEA.

5. Click on Debug and specify the port you specified while configuring the Tomcat; 1043 in our case.

And that is it. Click on Ok to save your changes, then start the debugging session by pressing the debug icon or by using the keyboard shortcut (shift + f9)

If all the configuration is set up correctly, you should see a notice that the IDE has successfully connected to the target VM in the Debug tab in the bottom console.

Please, note that you should be able to configure also other IDEs such as Eclipse, NetBeans, JDeveloper, etc. for remote debugging with Tomcat.

# Usefull commands for your Testserver
1. download stuff: weget URL
2. curl if wget is not available
3. import database: cat 20141202.sql.bz2 | bunzip2 | mysql -u user -ppassword database_name
