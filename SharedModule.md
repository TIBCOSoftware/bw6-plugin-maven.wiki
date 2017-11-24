# Accessing Shared Modules without importing them in the workspace

> This feature is only supported from BW 6.4.2 and BWCE 2.3.2. You will need the Studio from these versions. Earlier versions do not support this feature

## Step 1

Generate POM for your Application by right clicking on the Application and choosing the 'Generate POM for Application' menu item.

![](/images/GeneratePom.png)

## Step 2

Open the **Application Module** pom.xml and add the shared module dependency which is present in your **local maven repository**. In this example I have a LoggingModule jar file which is in my `~/.m2/repository` folder

![](/images/AddDependency.png)

**Save your pom.xml**

You should now see the Shared Module in the Studio *Project Explorer*. Note the different icon for the project which indicates that the Shared Module is referenced and not in the workspace.

![](/images/SharedModule.png)