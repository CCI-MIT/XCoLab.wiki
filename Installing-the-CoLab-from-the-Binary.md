> Note: This guide has not been updated for the current architecture yet. Please refer to Development Environment Setup, which describes the set up for Linux/MacOS.

In many cases, you don't need to have a full running development environment. All you need is a running instance of the CoLab. Please follow the this guide to set such an instance up on your machine. 
We assume that you have a working installation of Java 7 (`JAVA_HOME` most be set correctly) and MySQL 5.1 (or MariaDB) on your machine. 

1. Download bundles.tgz (ask Patrick where to find it)
2. Edit `BUNDLES/portal-setup-wizard.properties`. Set correct path to `liferay.home` (the BUNDLES directory) 
3.	Create a new MySQL Database (collation=utf8mb4) and a user for it. Assign the user all permissions to this database.
4.	Import the MySQL Dump into this database: `cat dump.sql.bz2 | bunzip2 | mysql -u MYUSER -p  MYDATABASE`
5.	Set the credentials to access the database in the config file: `BUNDLES/tomcat-7.0.42/conf/context.xml`.	Scroll to the Resource section and edit the attributes `url` (DB name), `username`, `password`. Note that the database name is part of the JDBC URL  

```xml
<Resource auth="Container" driverClassName="com.mysql.jdbc.Driver" maxActive="100" maxIdle="30" maxWait="10000" name="jdbc/LiferayPool" password="xcolab" type="javax.sql.DataSource" url="jdbc:mysql://127.0.0.1:3306/xcolab?useUnicode=true&amp;characterEncoding=UTF-8&amp;useFastDateParsing=true&amp;rewriteBatchedStatements=true" username="xcolab"/>
```

6.Set the port you’d like the CoLab to run on in `BUNDLES/tomcat-7.0.42/conf/server.xml`. Default is 18081: 

```xml
    <Connector port="18081" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="18444" URIEncoding="UTF-8" />
```

7.Define the amount memory you’d like to equip the CoLab with. We recommend at least 5GB Heap space (-Xmx) and 1GB PermGen. You can edit the defaults in `BUNDLES/tomcat-7.0.42/bin/setenv.sh`  

8.All done!  Start the server by calling startup.sh in `BUNDLES/tomcat-7.0.42/bin`: `sh startup.sh`

9.Watch the logs `tail -f BUNDLES/tomcat-7.0.42/logs/catalina.out`. If you see an exception about Expando, don't worry about it. 


### Other

* In case you'd like to allow your CoLab instance to send emails (use with caution), please add a file called `.xcolab.sendmails` to your BUNDLES directory. You can then configure your e-Mail settings in the control panel under `Server Administration`
* The anonymized database dumps shared by us have an Admin Account set up already for you. Username: `user10144` Password: `colab123`. In fact, you can log in as any user with that password. 
* The binary that's used as a basis for this setup guide does NOT include any avatars (photos). In case you're also missing the search index (as indicated by an empty result when you're using the search function to find 'test'), you can rebuild the search index using the control panel, under `Server Administration`: `Reindex all search indexes`
* Whenever you change something directly in the database, you need to flush the cache of the application in the control panel, under `Server Administration`