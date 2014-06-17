**The Service Builder cannot create the service classes, mysterious "symbol not found" errors occur.**

**Solution:** The service builder is not compatible with asterisk (\*) import statements which IntelliJ inserts automatically.
Go through your service classes and remove any occurrence of `import bla.foo.*`


**I changed something in the database, but Liferay does not pick it up (only after server restart).**
Login as admin, go to Control Panel -> Server Administration and execute `Clear database cache`.