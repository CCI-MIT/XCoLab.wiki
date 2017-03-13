# Required Software #

0. Install Java JDK 7 and JDK 8 from http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html and http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

0. Determine the Java home directory path (for JDK 8). Under Mac OS it's usually similar to `/Library/Java/JavaVirtualMachines/jdk1.8.0_91.jdk/Contents/Home`, but run `/usr/libexec/java_home` to be sure.
 Update your profile file to export your Java home directory env variable:
    ```sh
    nano ~/.profile
    ```

    Add the line:

    ```sh
    export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_91.jdk/Contents/Home
    ```

0. Install maven. On Mac OS with homebrew: `brew install mvn` or `brew install maven`

0. Install mysql. On Mac OS with homebrew:
   ```sh
   brew install mysql
   mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp
   ```

0. Make sure mysql is running. On Mac OS with homebrew: 
   ```sh
   brew tap homebrew/services
   brew services start mysql
   ```

# Setup for Development #

0. Lets call our deployment folder `XCOLAB_BUNDLES_DIR`

0. Download tomcat 8 and unzip it in XCOLAB_BUNDLES_DIR. The tomcat root directory should be `XCOLAB_BUNDLES_DIR\apache-tomcat-8.0.33`. Make sure you use that exact name (including the version).

0. Remember to change permissions in tomcat's bin folder for executable flags to all scripts  
$chmod +x *.sh

0. Clone XCoLab GitHub repository: https://github.com/CCI-MIT/XCoLab. Lets call the directory to which the repository was downloaded `XCOLAB_SRC`.

0. Create a file at you user directory home with the name .xcolab.application.properties

0. Copy file `XCOLAB_SRC/microservices/services/src/main/resources/application.properties` to `~/.xcolab.application.properties` and edit it to match your local configuration for mysql and your (fake) smtp server
    ```
    cp XCOLAB_SRC/microservices/services/src/main/resources/application.properties ~/.xcolab.application.properties
    ```
0. Copy file `XCOLAB_SRC/conf/deploy.properties` to `~/.xcolab.deploy.properties`, edit that file and set `liferay.auto.deploy.dir` to `XCOLAB_BUNDLES_DIR/deploy` (No need to create the deploy folder)
(i.e.: liferay.auto.deploy.dir=/Users/Beatrice/projects/XCOLAB_BUNDLES_DIR/deploy 
Take care that you have no spaces around the equals-sign '=' or after "/deploy"). 
    ```
    cp XCOLAB_SRC/conf/deploy.properties ~/.xcolab.deploy.properties
    ```
0. Now it's needed to put all "parent" artifacts in local maven repository, execute `mvn install -N` in following dirs
    ```
    XCOLAB_SRC
    XCOLAB_SRC/microservices
    XCOLAB_SRC/microservices/util
    ```

0. Install utility libraries
    ```
    cd XCOLAB_SRC/microservices/util/xcolab-utils
    mvn compile package install

    cd XCOLAB_SRC/microservices/util/service-utils
    mvn compile package install
    ```
    Make sure you have the correct version of JAVA JDK installed and set in the system PATH environment variable.    

0. Now put all missing "parent" artifacts in local maven repository, execute `mvn install -N` in following dirs
    ```
    XCOLAB_SRC/microservices/clients
    XCOLAB_SRC/microservices/services
    ```

0. Now we install entity utils dependencies by compiling with mvn clean compile package install clean :
    ```
    XCOLAB_SRC/microservices/clients/emails-client
    XCOLAB_SRC/microservices/clients/members-client
    XCOLAB_SRC/microservices/clients/admin-client
    XCOLAB_SRC/microservices/clients/comment-client
    XCOLAB_SRC/microservices/clients/activities-client
    XCOLAB_SRC/microservices/clients/modeling-client
    XCOLAB_SRC/microservices/clients/contestproposal-client
    ```
You may require to compile ROMA client. You can cd to this folder after downloading and unzipping the ROMA master from git which is located at this URL. Then after cd to core and client folders inside master folder ROMA-master/core  or ROMA-master/client. You can do this do mvn -DskipTests clean install  in first the folder called 'core' and then the folder called 'client'. https://github.com/jintrone/ROMA

0. Now we install entity-utils itself with mvn clean compile package install clean:
    ```
    XCOLAB_SRC/microservices/util/entity-utils/
    ```
0. Install the client libraries. Make sure you install the clients on the step above first, as other clients depend on them. You can use following bash script:
    ```

    cd XCOLAB_SRC/microservices/clients
    for D in *; do
        if [ -d "${D}" ]; then
            cd $D
    	    	    pwd
		    mvn clean compile package install clean
		    cd ..
        fi
    done
    ```
0. Create a database that uses "utf8mb4 collation" encoding and specify a user & password:
    ```sh
    mysql -u root -p 
    CREATE DATABASE xcolab
        CHARACTER SET utf8mb4
        COLLATE utf8mb4_unicode_ci;
     ```

0. Import newest database dump (ask Patrick for it):
    ```
    cat dump.sql.bz2 | bunzip2 | mysql -u liferay -p xcolab 
    ```

0. Install all services. You can use following bash script, which is also located at `XCOLAB_SRC/deployServices.sh`:
    ```
    cd XCOLAB_SRC/microservices/services
    for D in *-service; do
        if [ -d "${D}" ]; then
            cd $D
            pwd
            mvn clean compile package spring-boot:repackage
            cd ..
        fi
    done
    ```

0. Start the microservice server:

    ```sh 
    XCOLAB_BUNDLES_DIR/apache-tomcat-8.0.33/bin/startup.sh
    ```

0. Follow the logs:

    ```
    tail -f XCOLAB_BUNDLES_DIR/apache-tomcat-8.0.33/logs/catalina.out
    ```
0. Compile the view layer with:

0. Start the microservice server:

    ```sh 
        sh XCOLAB_SRC/deployView.sh
    ```
0. After all microservices have started at the apache server, start the view:
    ```sh 
        cd XCOLAB_SRC/view/target
        java -Xmx4096M -Xms4096M -jar xcolab-view-1.0-SNAPSHOT.jar
    ```
0. All should be ok just head to http://localhost:18082/
And the site will be there.
