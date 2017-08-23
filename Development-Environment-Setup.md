# Required Software #

## Java

The XCoLab is written in Java. You will need to install JDK 8 if you don't already have it, you can get it [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

## Mysql

In order to run the XCoLab locally, you will need to install MySQL. If you're on macOS with homebrew, see below for instructions, otherwise see [MySQL's getting started guide](https://dev.mysql.com/doc/mysql-getting-started/en/). 

1. Install MySQL
   ```sh
   brew install mysql
   mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp
   ```

2. Make sure MySQL is running
   ```sh
   # Install the brew services untility
   brew tap homebrew/services

   # now you can start/stop/restart mysql easily (persists across restarts)
   brew services start mysql
   ```

# Setup for Development #

1. Clone the XCoLab GitHub repository: https://github.com/CCI-MIT/XCoLab. Lets call the directory to which the repository was downloaded `SRC`.

2. Create a database that uses "utf8mb4 collation" encoding and specify a user & password:
    ```sh
    mysql -u root -p -e 'CREATE DATABASE xcolab CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;'
     ```

3. Copy the file `SRC/conf/application.properties` to `~/.xcolab.application.properties` and edit it to match your local configuration for mysql:
    ```
    cp SRC/conf/application.properties ~/.xcolab.application.properties
    ```

4. Configure your database schema and initial data. You can use our database starter to get started with a new XCoLab instance:
    ```
    cat SRC/db/starter/xcolab-schema.sql | mysql -u xcolab_user -p xcolab
    cat SRC/db/starter/xcolab-data.sql | mysql -u xcolab_user -p xcolab
    ```

# Running a build and starting the servers #

## Using the command line

1. You can build all artifacts by running `./mvnw package` from the root directory of the repository.

2. You can start all servers by running `./startAll.sh` in the root directory.
    > Note: starting all servers will take a few minutes, but restarting only some of them will be much faster.

3. You can follow the progress by tailing all logs at once with this utility script: `./tailAll.sh`

4. Once all servers are started (no more log output), you can access the site here: http://localhost:18082/

## Using an IDE

Instead of building and running the servers from the command line, we recommend you use an IDE. We use IntelliJ IDEA, so here's a guide how to work with it:
* [[Working with IntelliJ IDEA]]