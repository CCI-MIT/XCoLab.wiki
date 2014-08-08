# How to Create a New Spring Portlet #

This article describes the necessary steps for creating a new Spring/Hibernate based portlet in the XCoLab project. The steps are explained by creating an example "staffmembers" portlet. The purpose of this example portlet is to display the name and optionally a photo of staff members and to be integrable into other pages, parameterized by type of staff members. This portlet can e.g. be integrated into the "About Advisory Board" page in order to display the advisory board members (with or without photo). 

## Create Model at Service Layer ##

First, define the models you require in your portlet in the database service layer. In XCoLab, this layer is defined in the directory `services/plansProposalFacade`.

You define models by describing them in a services XML file, which is then used by a Service Builder to generate all necessary files, such as Java model and service classes.
In our case, this is done in the file `services/plansProposalFacade/plansProposalFacade-portlet/src/main/webapp/WEB-INF/service.xml`. Add a line for the new portlet there:

```xml
<service-builder-import file="services/service-staffmembers.xml" />
```

Then, create the `service-staffmembers.xml` file by copying the file from another portlet and adjusting the entity definitions according to your needs. For the staffmembers portlet, it looks like this:


```xml
<?xml version="1.0"?>
<!--
  ~ Copyright (c) 2013. M.I.T. All Rights Reserved
  ~ Licensed under the MIT license. Please see http://www.opensource.org/licenses/mit-license.php
  ~ or the license.txt file included in this distribution for the full text of the license.
  -->

<!DOCTYPE service-builder PUBLIC "-//Liferay//DTD Service Builder 5.2.0//EN" "http://www.liferay.com/dtd/liferay-service-builder_5_2_0.dtd">
<service-builder package-path="com.ext.portlet.staffmembers">

    <entity name="StaffMember" local-service="true">
    	<column name="id" type="long" primary="true" />
    	<column name="userId" type="long" />
        <column name="categoryId" type="long" />
    	<column name="firstNames" type="String" />
    	<column name="lastName" type="String" />
    	<column name="url" type="String" />
    	<column name="photoUrl" type="String" />
    	<column name="sort" type="int" />


        <order by="">
            <order-column name="sort" order-by="asc" />
        </order>

        <finder return-type="Collection" name="UserId">
            <finder-column name="userId" />
        </finder>
    </entity>
</service-builder>
```

The order by statement is optional and defines a default ordering when retrieving data objects.
For relations, add a finder tag (such as UserId in the above example).

Now, the service can be built using the following command:

```xml
cd $XCOLAB_HOME/services/plansProposalsFacade/plansProposalsFacade-portlet
mvn liferay:build-service
```

After building, the new files for your models should have been generated (for example, `StaffMember.java` and `StaffMemberLocalService.java`). In addition, new entries for your models in the `portlet-model-hints.xml` file have been generated.

Open the `portlet-model-hints.xml` file and make sure that no hints from the existing models have been removed (by looking at it in your version control software). If information was removed, undo these changes (but keep the new models' entries).
You can add hints to your new models if desired. 

Reinstall the plansProposalFacade-service now:

```sh
cd $XCOLAB_HOME/services/plansProposalsFacade
mvn install -N

cd $XCOLAB_HOME/services/plansProposalsFacade/plansProposalsFacade-portlet-service
mvn compile package install

cd $XCOLAB_HOME/services/plansProposalsFacade/plansProposalsFacade-portlet
mvn compile package liferay:deploy -DskipTests=true
```

Although the model has been created in our project, the table still does not exist in the database. For this purpose, go to the `tables.sql` file and
copy the create statements for your new models. Replace any instance of the data type `LONG` with `BIGINT`, because otherwise MySQL interprets `LONG` as a `MEDIUM_TEXT` blob. Then, run the statements in your database (and probably save those queries somewhere for later migration on staging/production).


## Create the Actual Portlet ##

Now our data structure is setup, we can copy an existing portlet, rename it and adapt it for our purposes.
In this example, I copy the `feeds-portlet` directory and call it `staffmembers-portlet`. Necessary steps for adaptation:

1. Exchange the word `feeds` with `staffmembers` in all configuration files.
    Be sure to exchange it in all `xml` and `properties` files, especially in `WEB-INF` and `META-INF` and rename files with the word in it.

2. Remove all Java classes and jsp files and create a minimal example:
    Start with one controller with one method, which for the moment just renders a view:

    ```java
    @Controller
@RequestMapping("view")
public class StaffMembersController {
    @RequestMapping
    public String showStaffMembers(PortletRequest request, PortletResponse response, Model model) throws SystemException, PortalException {
        return "staffmembers";
    }
}
    ```

    Probably you will get many warnings in your IDE that the classes/imports could not be resolved, but that's ok for now. We will take care of it in a sec. 


    The string returned by the `showStaffMembers` method tells which view should be rendered. We create a file `staffmembers.jsp` in `WEB-INF/views/`:

    ```xml
    <jsp:root xmlns:c="http://java.sun.com/jsp/jstl/core"
        xmlns:jsp="http://java.sun.com/JSP/Page"
        xmlns:fn="http://java.sun.com/jsp/jstl/functions"
        xmlns:fmt="http://java.sun.com/jsp/jstl/fmt"
        xmlns:spring="http://www.springframework.org/tags"
        xmlns:form="http://www.springframework.org/tags/form"
        xmlns:collab="http://climatecolab.org/tags/collab_1.0"
        xmlns:liferay-ui="http://liferay.com/tld/ui"
        xmlns:portlet="http://java.sun.com/portlet_2_0" version="2.0">
        <jsp:directive.include file="./init.jspx" />

    <h1>Hello World</h1>


    </jsp:root>
    ```

    Be careful with uppercase view names! In my Mac OS development system, they were wrongly deployed to all lowercase files and lead to file not found exceptions then. 

    Be sure to keep the `init.jspx` file in the directory, too. 

3. Let's install our portlet:

    ```sh
    cd $XCOLAB_HOME/portlets/staffmembers-portlet
    mvn compile package liferay:deploy
    ```

4. We can now add the portlet as a module in Intellij IDEA, so that the dependencies can be resolved and code completion works.
    - Right click on the project root and select `Open Module Settings`. Click the `+` and select `Import module`.
    - Select the new portlet's directory.
    - At the next screen, choose `Import module from external model` and select `Maven`.
    - Finally, hit next until the module is defined. If you exit the settings window, it asks you to reload the project.
    - After the reload, there should be no errors popping up in your Controller class anymore. 

5. To try out our basic Hello World portlet, go to your local installation of XCoLab and login with an administrator account (if you did not set up an admin account yet, read [How to Change a User's Role] (https://github.com/CCI-MIT/XCoLab/wiki/Change-a-User's-Role)). Then, create a new test page and add our new portlet to that test page.
    The steps how to do that are shown in this [explanation video](https://www.dropbox.com/s/iq4r1kref2fh3fs/createpageaddportlet.mov).

    If everything is correct, it should display Hello World. If not, check your server logs for exceptions and check the configuration files for eventual mistakes. 
