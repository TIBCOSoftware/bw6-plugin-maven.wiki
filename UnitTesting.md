# **Running Test Assertions in BusinessWorks**

##  **Introduction**

This document provides demo instructions for running Test Assertions in BusinessWorks 6.5 with the BusinessWorks Maven Plugin.
The test assertions feature provides the capability to run unit tests within BusinessWorks 6.5.  Unit tests focus on testing small “units” of work, which in BusinessWorks maps to individual sub-processes.  Ideally this is done in a standalone manner, with no touchpoints with or dependencies on other components or interfaces. This is distinct from interface or system testing which would test the service/operation as a whole.  Interface tests could be run using other tools such as SOAP UI.

By design, BusinessWorks test assertions don’t test the top-level process – they only test sub-processes. For example, if you had an EMS receiver as the start of a top-level process this would require an interface to EMS to run the tests which creates a dependency.

While test assertions have been available in previous versions of BusinessWorks, these instructions are specific to BW 6.5 which introduced the ability to run unit tests in isolation, i.e. just test individual sub-processes using Maven without having to start the whole service.  BW 6.5 also introduces new capability around unit test reporting and test coverage reporting.

## **Pre-requisites**
•	BW 6.5.0 (with no HFs) – there is a known issue with BW 6.5.0 HF3 (and possibly HF1 and HF2).  If HF3 is currently installed it is possible to temporarily move the contents of <TIBCO HOME>\bw\6.5\system\hotfix to another directory to run this demo

•	Maven:
https://maven.apache.org/download.cgi

•	BusinessWorks Maven Plugin – follow instructions here:
https://github.com/TIBCOSoftware/bw6-plugin-maven

•	UnitTestDemo.zip downloaded in an accessible location

##  **Opening Demo Project and Overview of Processes**

1.	Open Business Studio for BusinessWorks and create a new Workspace
2.	Go to File -> Import -> General -> Existing Studio Projects Into Workspace and hit Next:

[[images/import_studio_project1.png]]

3.	Select the “Select archive file” radio button and browse to the supplied UnitTestDemo.zip file then hit Finish:

[[images/import_archive_project2.png]]

4.	In the Project Explorer window drill down through the Processes in the demo project and open the UnitsService Process.  This is the top level process which offers two REST calls to retrieve distance unit and temperature unit:

[[images/studio_bwp_process3.png]]

## Manually Running an Interface Test
This section isn’t required to run the unit tests, but may be useful for understanding of the demo project.

1.	Test that the service runs through the Swagger tester.  Go to Run -> Debug Configurations -> BusinessWorks Application -> BWApplication then hit Debug:

[[images/debug_configurations4.png]]

2.	In the Console window type:
lrestdoc

[[images/lrestdoc5.png]]

3.	 Copy the Discovery URL into a browser, click on Show/Hide next to the UnitsService and enter “NAM” in the region field then hit “Try it out”:

[[images/swagger6.png]]

4.	You should get a response that looks something like the following:

[[images/swagger7.png]]

5.	Change the value in Region to be “EMEA” and hit “Try it out” again.
6.	Back in Business Studio click on the red square above the Console tab to stop debugging, then click on the Design perspective in the top right-hand corner.

## Adding Unit Tests Assertions

This section assumes you have already opened the demo project as described above.

1.	In Business Studio, right-click on the Tests folder for the demo project in Project Explorer and choose New -> Add Test File (note, in new projects you’ll either need to explicitly state that you want to create a Tests folder in the Create Project wizard or right-click on the project and choose New -> Tests Folder).  Leave the Test folder as default and change the File name to GetDistanceUnit-NAM.bwt and hit Next:

[[images/new_test_file8.png]]

2.	Add GetDistanceUnit.bwp to the process then hit Finish:

[[images/new_test_file9.png]]

3.	Open GetDistanceUnit.bwp from Project Explorer, click within the boundaries of the distance.GetDistanceUnit process (green box in the screenshot) and select the Properties tab.  As we’ve added this process to a Test File, the Tests tab should now appear – click on it.  The Test file we just created will be selected in the Available Tests dropdown:

[[images/process_tests_tab10.png]]

4.	Right-click on the Start activity and choose Add Test -> Add Input.  In the Content field for “region” enter NAM (note no quotes around NAM):

[[images/test_input11.png]]

> Note : From BW 6.7.0 & Maven plugin 2.8.0 onwards, you can provide external XML file for Start activity mocking input.

[[images/startinputxmlfile.png]]

> Note : you don’t have to save the process after adding test inputs and assertions

5.	Right-click on the End activity and choose Add Test -> Add Input, then click on the Tests tab under Properties and expand AssertType+ and $End-input (i.e. both sides of the mapper):

[[images/end_activity_input12.png]]

6.Drag the “string|boolean|…” element from the right-hand side onto any element on the left hand side of the mapper underneath $End-input.  It will bring up a wizard to choose the type.  Choose string and hit Finish:

[[images/assertion13.png]]

7.It should now show testInput and goldInput fields:

[[images/assertion14.png]]

8.	Drag “unit” from the left-hand side onto testInput.  This is the value that you are evaluating in the assertion.  In the goldInput enter “miles”:

[[images/assertion15.png]]

9.	Right-click on AssertType and choose Duplicate. Right-click on Primitive-Assertion and choose Expand All.  Under the second AssertType element right-click on AssertType and choose Remove Mapping.  Drag the “string | boolean…” field from the right-hand side to any element under $End-input on the left and choose “boolean” this time.  Drag the “metric” element from the left onto the testInput field under Boolean and enter false() in the goldInput field:

[[images/assertion16.png]]

10.	In a similar way to above, complete the mappings so that you also assert "subUnitType" and "numberOfSubUnits"

It should look like this:

[[images/assertion17.png]]

11.	This has completed the assertions for the first unit test.  Now, add another test file.  Right-click on the Tests folder in Project Explorer and choose New -> “Add Test File”.  Change the file name to be GetDistanceUnit-EMEA.bwt then hit Next:

[[images/new_test_file18.png]]

12.	Select GetDistanceUnit.bwp and hit Finish:

[[images/new_test_file19.png]]

13.	Open GetDistanceUnit.bwp from Project Explorer, click within the boundaries of the distance.GetDIstanceUnit process (green box in the screenshot) and select the Properties tab.  Click on the Tests tab.  The /demo/Tests/GetDistanceUnit-EMEA test file should be selected in the dropdown.  If not, select it now:

[[images/bwp_file20.png]]

14.	Right-click on the Start activity and go to Add Test -> Add Input.  Ensure that the TestFile at the top of the tests file shows it is GetDistanceUnit-EMEA.  If not, go back to the previous step and select it in the Test properties for the Process.  In the region field, enter EMEA:

[[images/start_activity21.png]]

15.	Right-click on the End activity and choose Add Test -> Add Input.  Ensure that the TestFile at the top is GetDistanceUnit-EMEA.  If not, go back and select it in the Test properties for the Process.  It should now look like this:

[[images/assertion22.png]]

16.	Repeat the process that was followed above for GetDistanceUnit-NAM to set the assertions for GetDistanceUnit-EMEA with "unit","metric","subUnitType"and "numberOfSubUnits"

It should now look like the following:

[[images/assertion23.png]]

## Running the Unit Tests in Business Studio

1.In Business Studio, right-click on demo.application and choose Generate POM for Application.  Set Tibco Home as the TIBCO Home for your BW installation with no trailing slash, e.g. C:\tibco\bw650 for Windows.  Set BW Home as the relative path to the version-specific BW folder under TIBCO Home (with leading slash and no trailing slash), e.g. \bw\6.5 for Windows.  Hit Finish:

[[images/pom_generation24.png]]

2.This will now have converted the existing projects to Maven nature, added a new project called demo.application.parent and created pom.xml files in all projects:

[[images/parent_creation25.png]]

3.Go to Run -> Debug Configurations, right-click on Maven Build and choose New.  For the Base directory choose Browse Workspace and choose demo.application.parent.  In goals enter “clean initialize site package”, then hit Debug:

[[images/maven-run_configration26.png]]

4.The tests will now be executed and the output shown in the Console window.  We should see that one of the Tests has succeeded and one has failed.  This has also caused the build to fail:

[[images/console27.png]]

5.Open GetDistanceUnit.bwp and select the Mapper activity, then the Properties tab and Input.  It’s now obvious that there is a copy/paste error in the Otherwise clause for the unit element which incorrectly maps to “miles”:

[[images/input_correction28.png]]

6.Set the unit under Otherwise to be “kilometres”:

[[images/input_correction29.png]]

7.Save the Process

8.Go back to Run -> Debug Configurations, choose Maven Build -> New_configuration and hit Debug:

[[images/maven_run_configuration30.png]]

9.Again the tests will be run and this time both tests should complete successfully:

[[images/console31.png]]

The ear file will now have successfully have been built and is located at <workspace location>\demo.application\target\demo.application_1.0.0.ear

## Running Maven from the command line

1.Go to your command prompt/terminal of choice.  Navigate to the location of your demo.application.parent project.  
2.Run:
mvn clean initialize site package
This should produce the same results as running Debug from within Business Studio:

[[images/cmd_prompt32.png]]

[[images/cmd_prompt33.png]]

## Unit Test Reports and Test Coverage Reports

The “site” goal that we included in both the Maven debug configuration in Business Studio and on the command line produces unit test reports and test coverage reports.  These test reports are located at <workspace location>\demo.application\target\site.  
1.Open index.html using your browser of choice
2.Select Project Reports -> bwtest.  This shows a summary of the tests that were run and whether they passed or failed:

[[images/test_report34.png]]

3.From the same folder, open bwcoverage.html.  This shows a summary of which processes and activities are covered by unit tests, for the entire project and as breakdown for each process:

[[images/test_report35.png]]

Note that the top-level process isn’t included in this list as it can’t be unit tested.  This could be used within CI tools such as Jenkins to ensure that a certain percentage of tests are covered in order to allow a build to proceed.

## Limitations

* Only sub-processes can be used for unit testing – top-level processes aren’t supported
* Only simple (primitive) assertions are currently supported
* BusinessWorks needs to be installed on the same server where the tests are to be run
* Mocking of outbound service calls, e.g. invoke REST API, DB calls, EMS queue sender, is not currently supported, but is planned for future releases
* Unit Tests can currently only be invoked via Maven


## Recommendations/Best Practice
* Keep sub-processes small so that they perform distinct functions which can be individually unit tested
* Keep top-level processes thin so that they only perform transport-level logic.  Mappings and transformation can then be performed in sub-processes which can be unit tested
* Keep one unit test (and one process) per test file and use a suitable naming standard so that it’s obvious what each file is used for.

## Tips and Other Considerations
* When specifying inputs to a start activity and adding assertions, make sure that the Test File is correct – it tends to revert to the last Test File that was added.  Go to the Tests tab in the Process-level properties to change this
* This document uses assertions on the End activity, but they can be used on any activity that has an Output
* TIBCO Home and BW Home can be changed in the pom.xml file of the application, e.g. demo.application.  If using the Maven editor in Business Studio the values are in the Properties section of the Overview:
 
[[images/tibco_home_change36.png]]

* The following goals can be used with the BW Maven plug-in:
1. clean – remove files generated by previous build 
2. initialize – initialize build state.  Always include
3. site – generate the project’s site documentation, including unit test reports and test coverage reports
4. test – run unit tests
5. package – Build the BW ear file. Note that this also runs test, so don’t specify test if you’re including package
6. deploy – deploy to target environment

These goals are all part of the standard Maven Lifecycle.  More information on the Maven lifecycle is available here:
https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html
•	Maven can be called from CI tools such as Jenkins







