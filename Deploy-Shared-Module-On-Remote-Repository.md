
# Deploy Shared Module on Remote Repository


## Step 1

Import or Create shared module which you want to publish on remote repository.

## Step 2

Right click on Shared Module and select "Generate POM for Shared module" option. It will generate the POM for shared module.

## Step 3

Add the remote repository details in generated shared module POM in the following format:

`<distributionManagement>`<br>
    `<snapshotRepository>`<br>
    `<id>test-repo</id>`<br>
    `<url>http://nexus.test.com/nexus/content/repositories/releases/</url>`<br>
    `</snapshotRepository>`<br>
  `</distributionManagement>`
  

where `<id>` is the remote repository id and `<url>` is the remote repository url

 ## Step 4
 
Mention the repository id and credential details in settigs.xml present in .m2 repository. Create settings.xml if it is not present. Make sure the repository id is same in settings.xml and pom.xml

`<servers>`<br>
        `<server>`<br>
            `<id>test-repo</id>`<br>
            `<username>$usename</username>`<br>
            `<password>$password</password>`<br>
        `</server>`<br>
		`</servers>`

 

## Step 5

Right click on Shared module and Create new "Run\Debug Configuration" for Maven. Select shared module project and execute "clean deploy" goal. This will deploy the shared module on remote repository mentioned in Shared module's POM.xml

