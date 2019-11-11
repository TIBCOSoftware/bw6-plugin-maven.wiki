# **Running Test Assertions in BusinessWorks**

##  **Introduction**

This document provides demo instructions for running Test Assertions using "Activity" mode in BusinessWorks 6.6 and with the BusinessWorks Maven Plugin 2.4.0
The test assertions using "Activity" mode feature provides the capability to test complete activity output. 


## **Pre-requisites**
•	BW 6.6.0

•	Maven:
https://maven.apache.org/download.cgi

•	BusinessWorks Maven Plugin 2.4.0 – follow instructions here:
https://github.com/TIBCOSoftware/bw6-plugin-maven


## Adding Unit Tests Assertions

This section assumes you have already opened the sample project.
1. In Business Studio,right click on module Project and Click on New->Test Folder option. This will add test folder in your module project

2.	Right-click on the Tests folder and choose New -> Add Test File . While adding the test file select the suprocess for which you want to add test.

[[images/new_test_file8.png]]

3.	Right click on the Activity from the subprocess for which you need to test and Click on "Add Test -> Add Assertion" option. This will add the "Test" tab



4.	Open the "Test" tab. You will see Assertion Mode option which will have the "Primitive" and "Activity" mode options. Using "Primitive" mode user can test only the Prmitive type elements.To add primitive mode please refer page abc. Using "Activity" mode User can able to test the the complete activity output which could be a complex schema. 

[[images/snap1.jpg]]

5.	Select "Activity" option. Map Activity (In Image you can see it's Mapper) to the "activityTestInput" field. Under the Assert Type node the complete activity output schema will get loaded with editable values field. User need to add gold values in those field. 

[[images/snap2.jpg]]

Note, you don’t have to save the process after adding test inputs and assertions. Also If the schema having the fields with data type decimal, double, float then add the value in the decimal format for e.x 1.2 or 4.3234 likewise



## Running the Unit Tests in Business Studio

1.In Business Studio, right-click on demo.application and choose Generate POM for Application.  Set Tibco Home as the TIBCO Home for your BW installation with no trailing slash, e.g. C:\tibco\bw660 for Windows.  Set BW Home as the relative path to the version-specific BW folder under TIBCO Home (with leading slash and no trailing slash), e.g. \bw\6.6 for Windows.  Hit Finish:

[[images/pom_generation24.png]]

2.This will now have converted the existing projects to Maven nature, added a new project called demo.application.parent and created pom.xml files in all projects:

[[images/parent_creation25.png]]

3.Go to Run -> Debug Configurations, right-click on Maven Build and choose New.  For the Base directory choose Browse Workspace and choose demo.application.parent.  In goals enter “clean initialize site package”, then hit Debug:

[[images/maven-run_configration26.png]]

4.The tests will now be executed and the output shown in the Console window.  

[[images/console27.png]]


## Recommendations/Best Practice
* Keep sub-processes small so that they perform distinct functions which can be individually unit tested
* Keep top-level processes thin so that they only perform transport-level logic.  Mappings and transformation can then be performed in sub-processes which can be unit tested
* Keep one unit test (and one process) per test file and use a suitable naming standard so that it’s obvious what each file is used for.

## Tips and Other Considerations
* When specifying inputs to a start activity and adding assertions, make sure that the Test File is correct – it tends to revert to the last Test File that was added.  Go to the Tests tab in the Process-level properties to change this
* This document uses assertions on the End activity, but they can be used on any activity that has an Output
* TIBCO Home and BW Home can be changed in the pom.xml file of the application, e.g. demo.application.  If using the Maven editor in Business Studio the values are in the Properties section of the Overview:
 
[[images/tibco_home_change36.png]]









