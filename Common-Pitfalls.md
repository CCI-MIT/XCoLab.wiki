**The Service Builder cannot create the service classes, mysterious "symbol not found" errors occur.**

**Solution:** The service builder is not compatible with Star(\*)-import statements which IntelliJ inserts automatically.
Go through your service classes and remove any occurrence of `import bla.foo.\\*`