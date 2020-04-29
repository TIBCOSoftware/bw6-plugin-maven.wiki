##  **Introduction**

"bwdesignUtility" maven goal provides a command line interface to validate BW project and generate the process diagram for the same. This wiki page has steps to run the "bwdesignUtility" goal.

## **Prerequisites**
•        Apche Maven: https://maven.apache.org/download.cgi>
<br>•        BusinessWorks Installer BW 6.6.1 /BWCE 2.5.3
<br>•        BusinessWorks Maven Plugin 2.7.0 – https://github.com/TIBCOSoftware/bw6-plugin-maven/releases 

All Prerequisites should be installed on the same machine.



## Running "bwdesignUtility" goal
This section assumes that the user already has BW Unit Test Project with POM generated includes valid Tibco Home and BW Home
 
1. Navigate to BW unit test parent project workspace and open the command prompt or Git Bash
2. To validate BW project run the "bwdesignUtility" goal by passing the "commandName" argument with value "validate" in a following way:
  <br> **_mvn com.tibco.plugins:bw6-maven-plugin:bwdesignUtility -DcommandName=validate_**. 
<br>This will validate the BW project

`Microsoft Windows [Version 10.0.18362.657]`
`(c) 2019 Microsoft Corporation. All rights reserved.`

`C:\Users\sdarekar\workspace\BW6.6.1V15\UnitTestDemoProject.application.parent>mvn com.tibco.plugins:bw6-maven-plugin:bwdesignUtility -DcommandName=validate`
<br>`[INFO] Scanning for projects...`
<br>`[INFO] Starting Maven Build for BW6 Project.................................`
<br>`[INFO] Checking for In-Project JAR dependencies if any and Pushing them to Local Maven Repository`
<br>`[INFO] ------------------------------------------------------------------------`
<br>`[INFO] Reactor Build Order:`
<br>`[INFO]`
<br>`[INFO] UnitTestDemoProject.application.parent                             [pom]`
<br>`[INFO] UnitTestDemoProject                                           [bwmodule]`
<br>`[INFO] UnitTestDemoProject.application                                  [bwear]`
<br>`[INFO]`
<br>`[INFO] --------< com.tibco.bw:UnitTestDemoProject.application.parent >---------`
<br>`[INFO] Building UnitTestDemoProject.application.parent 1.0.0-SNAPSHOT     [1/3]`
<br>`[INFO] --------------------------------[ pom ]---------------------------------`
<br>`[INFO]`
<br>`[INFO] --- bw6-maven-plugin:2.6.0:bwdesignUtility (default-cli) @ UnitTestDemoProject.application.parent ---`
<br>`[INFO]`
<br>`[INFO] ------------------< com.tibco.bw:UnitTestDemoProject >------------------`
<br>`[INFO] Building UnitTestDemoProject 1.0.0-SNAPSHOT                        [2/3]`
<br>`[INFO] ------------------------------[ bwmodule ]------------------------------`
<br>`[INFO]`
<br>`[INFO] --- bw6-maven-plugin:2.6.0:bwdesignUtility (default-cli) @ UnitTestDemoProject ---`
<br>`[INFO]`
<br>`[INFO] ------------< com.tibco.bw:UnitTestDemoProject.application >------------`
<br>`[INFO] Building UnitTestDemoProject.application 1.0.0-SNAPSHOT            [3/3]`
<br>`[INFO] -------------------------------[ bwear ]--------------------------------`
<br>`[INFO]`
<br>`[INFO] --- bw6-maven-plugin:2.6.0:bwdesignUtility (default-cli) @ UnitTestDemoProject.application ---`
<br>`[info] ---------------------Validating BW Project-----------------------`
<br>`org.eclipse.m2e.logback.configuration: The org.eclipse.m2e.logback.configuration bundle was activated before the state location was initialized.  Will retry after the state location is initialized.`
<br>`org.eclipse.m2e.logback.configuration: Logback config file: C:\Users\sdarekar\workspace\BW6.6.1V15\.metadata\.plugins\org.eclipse.m2e.logback.configuration\logback.1.6.2.20151013-0836.xml`
<br>`TIBCO ActiveMatrix BusinessWorks version 6.6.1 V15 2020-04-07, build V15, 2020-04-07`
<br>`Workspace [C:\Users\sdarekar\workspace\BW6.6.1V15]`

<br>`BusinessWorks Design Time Console`

<br>`Type 'help' or 'help -a|-all' for the list of available commands`
<br>`and 'help command' for help on any specific command.`
<br>`Enter 'exit' to exit the shell.`

<br>`bwdesign>`


<br>`[INFO]Validation started for the module [UnitTestDemoProject]`
<br>`[INFO]No validation errors found for the module [UnitTestDemoProject]`
<br>`[INFO]Validation started for the module [UnitTestDemoProject.application]`
<br>`[INFO]No validation errors found for the module [UnitTestDemoProject.application]`
<br>`[INFO]Validation started for the module [UnitTestDemoProject.application.parent]`
<br>`[ERROR]Unable to load bundle for the BW module [UnitTestDemoProject.application.parent]. Check if it exists.`
<br>`[INFO]Found 0 errors and 0 warnings in module [UnitTestDemoProject.application.parent]`
<br>`[INFO]Found 0 errors and 0 warnings in module [UnitTestDemoProject.application]`
<br>`[INFO]Found 0 errors and 0 warnings in module [UnitTestDemoProject]`

<br>`bwdesign>`
<br>`[INFO] ------------------------------------------------------------------------`
<br>`[INFO] Reactor Summary for UnitTestDemoProject.application.parent 1.0.0-SNAPSHOT:`
<br>`[INFO]`
<br>`[INFO] UnitTestDemoProject.application.parent ............. SUCCESS [  0.332 s]`
<br>`[INFO] UnitTestDemoProject ................................ SUCCESS [  0.572 s]`
<br>`[INFO] UnitTestDemoProject.application .................... SUCCESS [ 27.366 s]`
<br>`[INFO] ------------------------------------------------------------------------`
<br>`[INFO] BUILD SUCCESS`
<br>`[INFO] ------------------------------------------------------------------------`
<br>`[INFO] Total time:  30.440 s`
<br>`[INFO] Finished at: 2020-04-22T16:20:11+05:30`
<br>`[INFO] ------------------------------------------------------------------------`


3. To generate the process diagram for the project enter "bwdesignUtility" goal by passing the commandName argument with value "gen_diagrams" in the following way:
<br>   **_mvn com.tibco.plugins:bw6-maven-plugin:bwdesignUtility -DcommandName=gen_diagrams_** .
<br> This will generate a process diagram in "resources" folder of BW application project.


<br>`C:\Users\sdarekar\workspace\BW6.6.1V15\UnitTestDemoProject.application.parent>mvn com.tibco.plugins:bw6-maven-plugin:bwdesignUtility -DcommandName=gen_diagrams`
<br>`[INFO] Scanning for projects...`
<br>`[INFO] Starting Maven Build for BW6 Project.................................`
<br>`[INFO] Checking for In-Project JAR dependencies if any and Pushing them to Local Maven Repository`
<br>`[INFO] ------------------------------------------------------------------------`
<br>`[INFO] Reactor Build Order:`
<br>`[INFO]`
<br>`[INFO] UnitTestDemoProject.application.parent                             [pom]`
<br>`[INFO] UnitTestDemoProject                                           [bwmodule]`
<br>`[INFO] UnitTestDemoProject.application                                  [bwear]`
<br>`[INFO]`
<br>`[INFO] --------< com.tibco.bw:UnitTestDemoProject.application.parent >---------`
<br>`[INFO] Building UnitTestDemoProject.application.parent 1.0.0-SNAPSHOT     [1/3]`
<br>`[INFO] --------------------------------[ pom ]---------------------------------`
<br>`[INFO]`
<br>`[INFO] --- bw6-maven-plugin:2.6.0:bwdesignUtility (default-cli) @ UnitTestDemoProject.application.parent ---`
<br>`[INFO]`
<br>`[INFO] ------------------< com.tibco.bw:UnitTestDemoProject >------------------`
<br>`[INFO] Building UnitTestDemoProject 1.0.0-SNAPSHOT                        [2/3]`
<br>`[INFO] ------------------------------[ bwmodule ]------------------------------`
<br>`[INFO]`
<br>`[INFO] --- bw6-maven-plugin:2.6.0:bwdesignUtility (default-cli) @ UnitTestDemoProject ---`
<br>`[INFO]`
<br>`[INFO] ------------< com.tibco.bw:UnitTestDemoProject.application >------------`
<br>`[INFO] Building UnitTestDemoProject.application 1.0.0-SNAPSHOT            [3/3]`
<br>`[INFO] -------------------------------[ bwear ]--------------------------------`
<br>`[INFO]`
<br>`[INFO] --- bw6-maven-plugin:2.6.0:bwdesignUtility (default-cli) @ UnitTestDemoProject.application ---`
<br>`[info] ---------------------Generating Process diagram-----------------------`
<br>`org.eclipse.m2e.logback.configuration: The org.eclipse.m2e.logback.configuration bundle was activated before the state location was initialized.  Will retry after the state location is initialized.`
<br>`org.eclipse.m2e.logback.configuration: Logback config file: C:\Users\sdarekar\workspace\BW6.6.1V15\.metadata\.plugins\org.eclipse.m2e.logback.configuration\logback.1.6.2.20151013-0836.xml`
<br>`TIBCO ActiveMatrix BusinessWorks version 6.6.1 V15 2020-04-07, build V15, 2020-04-07`
<br>`Workspace [C:\Users\sdarekar\workspace\BW6.6.1V15]`

<br>`BusinessWorks Design Time Console`

<br>`Type 'help' or 'help -a|-all' for the list of available commands`
<br>`and 'help command' for help on any specific command.`
<br>`Enter 'exit' to exit the shell.`

<br>`bwdesign>`
<br>`bwdesign>`
<br>`[INFO] ------------------------------------------------------------------------`
<br>`[INFO] Reactor Summary for UnitTestDemoProject.application.parent 1.0.0-SNAPSHOT:`
<br>`[INFO]`
<br>`[INFO] UnitTestDemoProject.application.parent ............. SUCCESS [  0.380 s]`
<br>`[INFO] UnitTestDemoProject ................................ SUCCESS [  0.503 s]`
<br>`[INFO] UnitTestDemoProject.application .................... SUCCESS [ 27.972 s]`
<br>`[INFO] ------------------------------------------------------------------------`
<br>`[INFO] BUILD SUCCESS`
<br>`[INFO] ------------------------------------------------------------------------`
<br>`[INFO] Total time:  30.861 s`
<br>`[INFO] Finished at: 2020-04-22T16:43:26+05:30`
<br>`[INFO] ------------------------------------------------------------------------`



4. To  validate BW project and generate process diagram for BW project sequentially, run the  "bwdesignUtility" command without passing an argument "commandName"
   <br>**_mvn com.tibco.plugins:bw6-maven-plugin:bwdesignUtility_**
   