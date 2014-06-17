**The Service Builder cannot create the service classes, mysterious "symbol not found" errors occur.**

The service builder is not compatible with asterisk (\*) import statements which IntelliJ inserts automatically.
Go through your service classes and remove any occurrence of `import bla.foo.*`
Use the following search query in IntelliJ (check regular expression) to find all problematic occurrences in the services layer: `import.*\W;`


**I changed something in the database, but Liferay does not pick it up (only after server restart).**

Login as admin, go to Control Panel -> Server Administration and execute `Clear database cache`.