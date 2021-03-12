
# Deploy Shared Module on remote repository


## Step 1

Import or Create the shared module which you want to publish on remote repository.

## Step 2

Right click on Shared Module and select "Generate POM for Shared module" option. It will generate the POM for shared module.

## Step 3

Add the remote repository details in generated shared module POM in the following format:

<distributionManagement>
    <snapshotRepository>
    <id>test-repo</id>
    <url>http://nexus.test.com/nexus/content/repositories/releases/</url>
    </snapshotRepository>
  </distributionManagement>
  
 ## Step 4
 
Mention the same id and credentials details in settigs.xml present in .m2 repository.Create settings.xml if it is not present.

<servers>
        <server>
            <id>test-repo</id>
            <username>$usename</username>
            <password>$password</password>
        </server>
		</servers>

 

## Step 5

Right click on Shared module and Create new "Run\Debug Configuration" for Maven. Select shared module project and execute "clean deploy" goal. This will deploy the shared module on remote repository mentioned in Shared module's POM.xml

