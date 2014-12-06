# Required Software #

1. Install Java JDK 7 from http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

* Determine the Java home directory path (under Windows it is usually similar to `C:\Program Files\Java\jdk1.7.0_67`).
* Add variable 'JAVA_HOME' to the environment variables with the value `C:\Program Files\Java\jdk1.7.0_67`.
* Update/create Path environment variable: prepend the value `%JAVA_HOME%\bin` to make Java available in the command line.
* Open a new command prompt (Winkey + R then type cmd) and run `java -version` to verify that it is correctly installed.

2. Download maven distribution from http://maven.apache.org/download.cgi and unzip the archive ( assuming `C:\Program Files\Apache Software Foundation\apache-maven-3.2.3`)
* Add the following environment variables:
```
M2_HOME: C:\Program Files\Apache Software Foundation\apache-maven-3.2.3

```
* Unzip the distribution archive, i.e. apache-maven-3.2.3-bin.zip to the directory you wish to install Maven 3.2.3. These instructions assume you chose C:\Program Files\Apache Software Foundation. The subdirectory apache-maven-3.2.3 will be created from the archive.
* Add the M2_HOME environment variable by opening up the system properties (WinKey + Pause), selecting the "Advanced" tab, and the "Environment Variables" button, then adding the M2_HOME variable in the user variables with the value C:\Program Files\Apache Software Foundation\apache-maven-3.2.3. Be sure to omit any quotation marks around the path even if it contains spaces. 
* In the same dialog, add the M2 environment variable in the user variables with the value %M2_HOME%\bin.
Optional: In the same dialog, add the MAVEN_OPTS environment variable in the user variables to specify JVM properties, e.g. the value -Xms256m -Xmx512m. This environment variable can be used to supply extra options to Maven.

* Update/create Path environment variable: prepend the value `%M2%` to make Maven available in the command line.
* Open a new command prompt (Winkey + R then type cmd) and run ```mvn --version``` to verify that it is correctly installed.

# Setup for Development #


1. Download Liferay 6.2 bundled with Tomcat (Community Edition) from http://www.liferay.com/downloads/liferay-portal/available-releases

2. Unzip downloaded bundle, let's call the target folder `XCOLAB_BUNDLES_DIR`

3. Clone XCoLab GitHub repository: https://github.com/CCI-MIT/XCoLab. Lets call the directory to which the repository was downloaded `XCOLAB_SRC`.

4. Add the following environment variables:
```XCOLAB_SRC=E:/dev/XCOLAB/XCOLAB_SRC <br/>
XCOLAB_BUNDLES_DIR=E:/dev/XCOLAB/XCOLAB_BUNDLES_DIR <br/>
TOMCAT_VERSION=7.0.42<br/>
```
