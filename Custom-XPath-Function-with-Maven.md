# Custom XPath Function with Maven
Please follow below steps to use Custom XPath Function(CXF) with BW - 6.8.0 and BWCE 2.7.1 and Maven Plugin 2.9.1

## Step 1 : Create Custom XPath Function Project and BW Application

- Follow the steps at TIBCO BW6 Documentation to create Custom XPath Project - [Creating Custom XPath Functions](https://docs.tibco.com/pub/activematrix_businessworks/6.6.1/doc/html/GUID-33FE3341-BB9B-44DD-A831-FC9ED96E99C1.html)

- [Using Custom XPath Functions at Design time and Runtime](https://docs.tibco.com/pub/activematrix_businessworks/6.6.1/doc/html/GUID-13795D07-F63C-4B27-8A6B-9E620A74BB16.html)


## Step 1
In the attached image "cxfpro" is the Custom XPath Project. Right-Click on the project, Select the option "Generate POM for CXF Project". It will mavenize the project and generates pom.xml for the CXF Project.
[[images/gpom.png]]

## Step 2 
Create new "Run\Debug Configuration" for Maven. Select CXF Project and execute "clean install" goal. This will install the CXF Project in local .m2 repository.

## Step 3
Open new eclipse workspace. Create new application project.

## Step 4

Generate POM for your Application by right clicking on the Application and choosing the 'Generate POM for Application' menu item.

[[images/appPOM.png]]

## Step 5

Open the **Application Module** pom.xml and add the shared module dependency which is present in your **local maven repository**. In this example I have a CXFPRO jar file which is in my `~/.m2/repository` folder

[[images/dependency.png]]

**Save your pom.xml**

You should now see the CXF Project in the Studio *Project Explorer*. Note the different icon for the project which indicates that the CXF Project is referenced and not in the workspace.

[[images/importedCXF.png]]
## Step 3 : Running Unit Tests & Package

