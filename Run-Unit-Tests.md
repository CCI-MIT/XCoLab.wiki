The unit tests for the service layer are located in `services/plansProposalFacade/plansProposalsFacade-portlet/src/test/java/com/ext/portlet/service/impl`.

They can be a little bit tricky to run: Here is a little How-To:

1. Create a new JUnit Run Configuration for one of the classes or methods.
2. Remove the `make` task before launch
3. Set the VM options to the following:
    `-ea -da:org.apache.lucene.analysis.Analyzer -Xms1024m -Xmx2048m -XX:PermSize=512m -XX:MaxPermSize=1024m`
    (The -da part disables assertions for the lucene Analyzer. Without it, the run fails because of different required lucene Analyzer versions, see https://code.google.com/p/googleappengine/issues/detail?id=8451).
4. Set `Use classpath of module` to the `plansProposalsFacade-portlet` module.
    The run configuration should now look like this: ![Run Config](http://i.imgur.com/82HWLmf.png)

5. Now, we need to change the class path of the module in scope test, so that every class is resolved correctly during the run. Open a terminal at `services/plansProposalsFacade/plansProposalsFacade-portlet`.
6. Create a new directory called `dependencies`.
7. Run `mvn dependency:copy-dependencies -DoutputDirectory=dependencies`. All necessary jars should be in the dependencies directory now. 
8. In IntelliJ, go into the module settings of `plansProposalsFacade-portlet`. Go to the `dependencies` tab.
9. Click on the little plus on the bottom left and select `jars or directories...`. Select the dependencies directory created earlier. Change the scope of this directory to `Test`.
10. Remove all other dependencies with the scope `Test` in the list.

You should be good to go now! Run the run configuration just created. The first run might take up to 25 minutes, because Spring needs to load the context. However, subsequent runs should be a lot faster (around 1 minute). 

