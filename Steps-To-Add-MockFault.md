[images/writeFileFaultMock.xml](https://github.com/SujataDarekar/bw6-plugin-maven/wiki/images/writeFileFaultMock.xml)
***
# **Mocking Support to BW Activities in BusinessWorks**

##  **Introduction**

This page provides steps to add mock Fault for BW activities in BusinessWorks 2.5.2 with the Maven Plugin- 2.6.0.
User can also mock faults thrown by activities so that they can test their exception handling logic and test all the transitions.
Currently, Mocking Feature doesn't support the main process. They only mock faults of the activities from sub-processes.


## **Pre-requisites**

•	Apche Maven:
https://maven.apache.org/download.cgi

•	BusinessWorks Maven Plugin with version 2.6.0 should be installed. Please download the BW6-Maven-Plugin 2.6.0 from here:
        https://github.com/TIBCOSoftware/bw6-plugin-maven/releases

•   Activities to be mocked should be present in sub-process where sub-process should be under Unit testing.

•   Generate valid Mock Fault XML file. Please refer section "Steps to Generate the Mock Fault File"
https://github.com/SujataDarekar/bw6-plugin-maven/wiki/Steps-To-Add-MockFault#steps-to-generate-the-mock-fault-file
 



## Adding Mock Fault to an Activity

This section assumes that you have already created the demo project with subprocess which has the activities whose faults to be mocked.

1. Right-click on module project and select New->Tests Folder. This will add the "Tests" folder in the module project.

[[images/image1.png]]


2. Right-click on the Tests folder in Project Explorer and choose New -> Add Test File. Change the Test File name if needed and hit Next which will show the wizard with a list of Sub-Processes. Select the subprocess having the activities to be mocked.

[[images/image2.jpg]]

[[images/image4.jpg]]




3. Right-click on the activity to mock fault and select an option "Add Mock Fault To Activity". 

[[images/ActivityFault1.png]]


4. New "Tests" tab will get added in the property section of activity after selecting the above option. This tab has "File Selector" to select the mock fault File. Select the output file using File Selector. user can provide the relative mock fault file in "Mock Fault File" field

[[images/ActivityFault2.png]]




## Running the Unit Tests in Business Studio

1. In Business Studio, right-click on .application and choose "Generate POM for Application".  Set Tibco Home as the TIBCO Home for your BW installation with no trailing slash, e.g. C:\tibco\bw651 for Windows.  Set BW Home as the relative path to the version-specific BW folder under TIBCO Home (with a leading slash and no trailing slash), e.g. \bw\6.5 for Windows.  Hit Finish:

[[images/image8.jpg]]


2. This will, now, convert the existing projects to Maven type and add a new project called *.application.parent and create pom.xml files in all projects:

[[images/image10.jpg]]


3. Right click on the parent project and run "test" goal

[[images/image9.jpg]]






##  **Steps to Generate the Mock Fault File**
1. Run the application in debug mode from the Business studio.
2. Select the "Fault" tab from the Job Data for an faulted activity  for which we need to generate the mock fault file.
3. Right click on the activity exception tag in Fault tab and copy the data by selecting the option "Copy Variables" as shown in below image:

[[images/ActivityFault3.png]]


4. Paste the copied data into the XML file

[[images/ActivityFault4.png]]



5. Please check attached file for more details.

   [writeFileFaultMock.xml](https://github.com/SujataDarekar/bw6-plugin-maven/wiki/images/writeFileFaultMock.xml)


## Limitations

* Only sub-processes can be used for unit testing – top-level processes aren’t supported
* Process Starter and SignIn activities don't provide the Mocking Support.
* BusinessWorks needs to be installed on the same server where the tests are to be run
* Unit Tests can currently only be invoked via Maven


***
