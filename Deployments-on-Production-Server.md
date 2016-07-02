We have a logic in place that will display a maintenance page while we are doing deployments. This page let's users subscribe to a mailing list that will send emails, once the site is back online. This page will guide you through the steps necessary to perform a full deployment of production that includes all portlets and the facade.

1.) Activate maintenance mode

```sh
sudo vim /etc/httpd/conf.d/virtualhosts.conf
```

Comment these two lines
```
# -- 1. Normal Operation: uncomment the following two lines 2. Maintenance mode: comment these two lines
#ProxyPassMatch / ajp://localhost:18010
#ProxyPassReverse / ajp://localhost:18010
```

Restart httpd

```sh
sudo /etc/init.d/httpd restart
```

At this time, the site should display the maintenance page.

2.) DB Backup

Perform a database backup

```sh
cd ~/db
mkdir 2015.XX.XX
cd 2015.XX.XX
mysqldump -u xcolab -p xcolab2 > xcolab2.sql
```

3.) Deployment

Pull changes from git

```sh
cd ~/XColab
git pull origin master
```

Check which portlets/modules have change and redeploy them accordingly. Whenever the service layer changes, make sure you do a full re-deployment:

```sh
cd ~/XCoLab/
sh ./deployColab.sh 
```

Watch the logs using `tail -f` and wait, until everything is deployed correctly:

After service builder changes, database migration will take a very long time - be careful not to restart tomcat during the migration.

Shutdown the tomcat instance

```sh
~/bundles2/tomcat-7.0.42/bin/shutdown.sh
```

Wait until the shutdown is completed and restart the instance

```sh
~/bundles2/tomcat-7.0.42/bin/startup.sh
```

After the startup, check if the site is rendered correctly: ```climatecolab.org:18081```

4.) Reenable public access

```sh
sudo vi /etc/httpd/conf.d/virtualhosts.conf
```

Comment these two lines
```
# -- 1. Normal Operation: uncomment the following two lines 2. Maintenance mode: comment these two lines
ProxyPassMatch / ajp://localhost:18010
ProxyPassReverse / ajp://localhost:18010
```

Restart httpd

```sh
sudo /etc/init.d/httpd restart
```

Send emails to people who have subscribed for updates

```sh
php ~/XCoLab/other/maintenance/climatecolab/scripts/sendEmails.php 
```