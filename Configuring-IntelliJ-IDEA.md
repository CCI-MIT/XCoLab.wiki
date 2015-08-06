# Adding a local Tomcat Server #

1. Start IntelliJ -> Go to Run -> Edit Configurations -> Add Tomcat Server -> Local 
2. Press Configure -> Add path to your local tomcat home directory 
3. Add the following VW options:
`-Dfile.encoding=UTF8 -Djava.net.preferIPv4Stack=true -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCES=false -Duser.timezone=GMT -Xmx2048m -XX:MaxPermSize=768m`
Or on a Mac: `-Dfile.encoding=UTF8 -Dorg.apache.catalina.loader.WebappClassLoader.ENABLE_CLEAR_REFERENCES=false -Xmx6G -XX:MaxPermSize=2024m -Dorg.apache.el.parser.SKIP_IDENTIFIER_CHECK=true -Duser.language=en -Duser.region=US -Dlog4j.ignoreTCL=true`
4. Go to Startup/Connection Tab
5. Add `CATALINA_BASE` with path to your local tomcat home directory (in "Run" and "Debug"!)

If you get an error that IntelliJ can't connect to the server, try these additional steps:

1. Add the following lines to CATALINA_OPTS in `XCOLAB_BUNDLES_DIR/tomcat-xxx/bin/setenv.sh` (or `.bat` on Windows): `-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote. port=8050 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false`
1. Edit the tomcat configuration you just created in IntelliJ (Run -> Edit Configurations -> [your tomcat server]) and set the JMX port to 8050 (or whatever port you specified in step 1)

# Working with JIRA Issues in IntelliJ IDEA #

For adding JIRA Issues to IntelliJ the following steps are required:

* Start IntelliJ -> Go to File -> Pugings -> Browse Repositories -> Type in: Atlassian Connector for IntelliJ IDE
* Install Connector and restart IntelliJ
* Sign in with your credentials @ https://climatecolab.atlassian.net
* Go to your profile and note down your username (ie testuser)
* In IntelliJ go to File -> Settings -> Other Settings -> Atlassian Connector - Project
* Add JIRA Server
```
Server Adress: https://climatecolab.atlassian.net
Username: testuser
Password: your JIRA password
```
* Test Connection
* Close the Settings and go to View -> Tool Windows -> Atlassian