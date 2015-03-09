This site reflects common pitfalls and solutions. For other common pitfalls please refer to the [ROMA Common Pitfalls](/CCI-MIT/ROMA/wiki/Common-Pitfalls) site.
***
**The Service Builder cannot create the service classes, mysterious "symbol not found" errors occur.**

The service builder is not compatible with asterisk (\*) import statements which IntelliJ inserts automatically.
Go through your service classes and remove any occurrence of `import bla.foo.*`
Use the following search query in IntelliJ (check regular expression) to find all problematic occurrences in the services layer: `import.*\W;`

You can configure IntelliJ to NOT replace multiple imports with Import *
***

**I changed something in the database, but Liferay does not pick it up (only after server restart).**

Login as admin, go to Control Panel -> Server Administration and execute `Clear database cache`.

***

**I created a bean which is supposed to be used in a form, e.g. the `ProposalAdvancingBean`. However when I save the form, the only message is `Internal server error. Contact the administrator` (and nothing in the logs).**

The bean does not have an empty default constructor (e.g. `public ProposalAdvancingBean()`). Add it then it should work. 

***

**A user has problems when logging in - he is stuck in a redirect loop**

The “request password reset” on the Control Panel doesn’t work - if it is activated, it leads to a redirect loop.

***

**The instance does not show any activity or users**

Log into the Admin Control Panel and reload the indices under `Site Administration`.

***

**Deploying a portlet is stuck after e.g  portlet installation will begin in a few seconds...**

(Taken from http://arcticfoxontheweb.blogspot.com/2010/10/my-portlets-wont-register-in-liferay.html)

1. Browse to [Tomcat Home Folder]/conf/Catalina/localhost/<br/>
See an xml file in there named after the portlet you're trying to deploy? Delete. 
2. Browse to [Tomcat Home Folder]/temp/<br/>
Any folders in there? Delete.
3. Browse to [Tomcat Home Folder]/webapps/<br/>
Any folders in there corresponding to any of the portlets you've been having trouble with? Delete.
4. Redeploy portlet and restart Tomcat.

***

**Deploying is stuck when deploying the service layer portlet (plansProposalsFacade-portlet)**
When your tomcat startup process is not proceeding at the following line:
Loading file:[Tomcat Home Folder]/webapps/plansProposalsFacade-portlet/WEB-INF/classes/service.properties your service Layer is kind of messed up and/or there is a mismatch between layer and database. In this case rebuild and redeploy the service layer. The following steps are necessary: <br/> 
1. Stop Tomcat<br/> 
2. Remove plansProposalsFacade-portlet from [Tomcat Home Folder]/webapps/<br/> 
3. Remove from [Tomcat Home Folder]/temp/<br/> 
4. Go to XCOLAB_SRC/scripts and run: rebuild-service-layer.sh or rebuild-service-layer.bat (Win)<br/> 
5. Restart Tomcat

***

**ClassLoader Problems of any kind**
To check which classes tomcat is loading add: **-verbose:class** to your tomcat parameters.
Here are a few links that might be useful when facing ClassLoader problems:

1. https://www.liferay.com/web/pmesotten/blog/-/blogs/classloading-in-liferay
2. http://charles.forsythe.name/home/-/blogs/classloading-liferay-tomcat-and-hell 
3. http://tmjee.blogspot.ch/2012/03/sharing-liferays-portal-classloader.html 

***