This page details how to configure specific aspects of Liferay.

# Logging
Liferay uses log4j for logging. Log4j let's administrators specify different log levels (`ERROR`, `WARN`, ...) for packages using `portal-log4j-ext.xml` in `tomcat-7.0.42/webapps/ROOT/WEB-INF/classes/META-INF`.

This file can be used to restrict log messages to specified levels on a package level:
```xml
<?xml version="1.0"?>
<!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">

<log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
        <logger name="org.xcolab">
                <level value="ERROR" />
        </logger>
        <logger name="com.ext.portlet">
                <level value="ERROR" />
        </logger>
        <logger name="com.liferay.portal">
                <level value="ERROR" />
        </logger>
</log4j:configuration>
```

Please note, that as of LR 6.2 you can only define additional log levels in this file. To override log levels defined in `portal-imp/META-INF/portal-log4j.xml` copy this file to `tomcat-7.0.42/webapps/ROOT/WEB-INF/classes/META-INF/portal-log4j.xml` and change the desired log levels.

To use logging in your source code, get an instance of the logger for your class:
```java
private Log _log = LogFactoryUtil.getLog(CLASSNAME.class);
```
And log with the appropriate level:
```java
_log.fatal("WARN level log");
```

If log4j-logging is not working properly, add `-Dlog4j.ignoreTCL=true` to `JAVA_OPTS`.

Additional information is available at [here](http://www.liferay.com/community/wiki/-/wiki/Main/How+to+configure+the+logs+in+Liferay/).