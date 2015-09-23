# Required Software #

1. Install Java JDK 7 from http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

2. Determine the Java home directory path (under Mac OS it's usually similar to `/Library/Java/JavaVirtualMachines/jdk1.7.0_79.jdk/Contents/Home`, but run `/usr/libexec/java_home` to be sure). Make sure you are using JDK 7, as JDK 8 will cause compilations errors.
 Update your profile file to export your Java home directory env variable:

    ```sh
    nano ~/.profile
    ```

    Add the line:

    ```sh
    export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_79.jdk/Contents/Home
    ```

3. Install maven. On Mac OS with homebrew: `brew install mvn` or `brew install maven`

4. Install mysql. On Mac OS with homebrew:
   ```sh
   brew install mysql`
   `mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp`
   ```

5. Make sure mysql is running. On Mac OS with homebrew: 
   ```sh
   brew tap homebrew/services
   brew services start mysql
   ```

# Setup for Development #


1. Download Liferay 6.2 bundled with Tomcat (Community Edition) from http://www.liferay.com/downloads/liferay-portal/available-releases

2. Unzip downloaded bundle, let's call the target folder `XCOLAB_BUNDLES_DIR`

3. Clone XCoLab GitHub repository: https://github.com/CCI-MIT/XCoLab. Lets call the directory to which the repository was downloaded `XCOLAB_SRC`.

3.1 get ROMA from https://github.com/CCI-MIT/ROMA and run `mvn clean compile install` in it's home directory

4. Copy file `XCOLAB_SRC/conf/deploy.properties` to `${HOME_DIR}/.xcolab.deploy.properties`, edit that file and set `liferay.auto.deploy.dir` to `XCOLAB_BUNDLES_DIR/deploy`
(i.e.: liferay.auto.deploy.dir=/Users/Beatrice/projects/XCOLAB_BUNDLES_DIR/deploy 
Take care that you have no spaces around the equals-sign '=' or after "/deploy"). 


5. Now it's needed to put all "parent" artifacts in local maven repository, execute `mvn install -N` in following dirs

    ```
    XCOLAB_SRC
    XCOLAB_SRC/taglibs
    XCOLAB_SRC/themes
    XCOLAB_SRC/services
    XCOLAB_SRC/portlets
    XCOLAB_SRC/hooks
    XCOLAB_SRC/layouts
    ```


6. Install plansProposalsFacade-service

    ```sh
    cd XCOLAB_SRC/services/plansProposalsFacade
    mvn install -N
    
    cd XCOLAB_SRC/services/plansProposalsFacade/plansProposalsFacade-portlet-service
    mvn compile package install
    ```

7. install common taglibs/libraries
    ```sh
    cd XCOLAB_SRC/taglibs/colabIceFacelets
    mvn compile package install

    cd XCOLAB_SRC/taglibs/colabJspTags
    mvn compile package install
    ```

8. Install plansProposalFacade-portlet
    ```sh
    cd XCOLAB_SRC/services/plansProposalsFacade/plansProposalsFacade-portlet
    mvn compile package liferay:deploy 
    ```

    if you get a mvn error while maven is downloading the file `jdbc-stdext-2.0.jar`, you can manually download it and install it with the following command (executed in the folder that contains the jar):
    ```sh
    mvn install:install-file -Dfile=jdbc-stdext-2.0.jar -Dpackaging=jar -DgroupId=javax.sql -DartifactId=jdbc-stdext -Dversion=2.0
    ````

    if you get a different mvn compilation error while invoking the command disable the execution of tests,    
    i.e. `mvn compile package liferay:deploy -DskipTests=true`

9. Install theme, layout tmpl and hooks
    ```sh
    cd XCOLAB_SRC/themes/climatecolab-theme
    mvn compile package liferay:deploy

    cd XCOLAB_SRC/layouts/climatecolab-layout
    mvn compile package liferay:deploy

    cd XCOLAB_SRC/hooks/climatecolab-hooks
    mvn compile package liferay:deploy
    ```

10. Install all portlets
    ```sh
    cd XCOLAB_SRC/portlets
    ```

    for each PORTLET go to PORTLET directory and execute
    mvn compile package liferay:deploy

    (ie you can use following bash script, which is also located at `XCOLAB_SRC/portlets/deployALL.sh`). You can ignore the error when deploying XCOLAB_SRC/portlets/userprofilenew-portlet

    ```sh
    for D in *; do
      if [ -d "${D}" ]; then
          cd $D
    	pwd
    	mvn compile package liferay:deploy
    	cd ..
      fi
    done
    ```


10. Edit file `XCOLAB_BUNDLES_DIR/tomcat-xxx/conf/context.xml`

    inside <Context></Context> add definition of jdbc/LiferayPool resource, IE: 

    ```xml
    <Resource auth="Container" driverClassName="com.mysql.jdbc.Driver" maxActive="100" maxIdle="30" maxWait="10000" name="jdbc/LiferayPool" password="liferay" type="javax.sql.DataSource" url="jdbc:mysql://localhost:3306/xcolab?useUnicode=true&amp;characterEncoding=UTF-8&amp;useFastDateParsing=false" username="liferay"/>
    ```
 By editing the 'server.xml' file, you can also set the port (if 8080 doesn't work, try 8081).

11. Copy `XCOLAB_SRC/conf/portal-ext.properties` to `XCOLAB_BUNDLES_DIR/tomcat-xxx/webapps/ROOT/WEB-INF/classes`

12. Copy images

    ```sh
    mkdir XCOLAB_BUNDLES_DIR/tomcat-7.0.42/webapps/ROOT/WEB-INF/classes/images
    cp XCOLAB_SRC/conf/member_photo.png XCOLAB_BUNDLES_DIR/tomcat-xxx/webapps/ROOT/WEB-INF/classes/images/
    ```

13. Import database dump. set up db user & password (if you used the supplied <context/> it is liferay:liferay). 

Before the import, make sure that your database uses "utf8mb4 collation" encoding:

```sh
mysql -u xcolab_username -pxcolab_password
CREATE DATABASE xcolab
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
 ```

14. It might be needed to increase permGen and Xmx, go to `XCOLAB_BUNDLES_DIR/tomcat-xxx/bin/` edit setenv.sh and change permgen to 512 and Xmx to 2048 (or higher if resources are available)

15. Unzip simulation client lib into `XCOLAB_BUNDLES_DIR/tomcat-xxx/lib/ext`

    ```sh
    cd XCOLAB_BUNDLES_DIR/tomcat-xxx/lib/ext
    unzip XCOLAB_SRC/other/simulation-client.zip 
    ```

16. Download `document_library.zip` and unpack it in `XCOLAB_BUNDLES_DIR/data`

17. Edit `XCOLAB_BUNDLES_DIR/portal-setup-wizard.properties` and verify the path to liferay.home is correct (`/Users/pdeboer/Documents/liferay/liferay-portal-6.2.0-ce-ga1` on my system)

18. Run the server:

    ```sh
    XCOLAB_BUNDLES_DIR/tomcat-xxx/bin/startup.sh
    ```

19. Follow the server logs:

    ```sh
    tail -f XCOLAB_BUNDLES_DIR/tomcat-xxx/logs/catalina.out
    ```

    If you get the following exception: "The database contains changes from a previous upgrade attempt that failed.", modify the `Release_` MySQL table and set the `state_` column of all rows to 0.
    If you get an error that another version of Liferay is to be deployed, in the `Release_` Table change the column `buildNumber` of the row with `releaseid` = 1 according to your version of Liferay (e.g. 6201 for Liferay 6.2.1)

20. If you're working on one of our test servers: Reset the e-Mail settings (Control Panel / Server Admin / Mail. Set the credentials for the SMTP server to something that doesn't work)