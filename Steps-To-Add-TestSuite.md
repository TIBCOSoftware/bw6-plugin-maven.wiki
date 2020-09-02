# **Adding and Running "Test Suite" in BusinessWorks**

##  **Introduction**

This document provides steps to add and Run the Test Suite in BusinessWorks 6.6.1 with BW Maven Plugin 2.7.0.
The Test Suite feature provides functionality to run set of test cases while running the "test" goal.


## **Pre-requisites**
• Apche Maven: https://maven.apache.org/download.cgi
<br>• BusinessWorks Installer BW 6.6.1 /BWCE 2.5.3
<br>• BusinessWorks Maven Plugin 2.7.0 – https://github.com/TIBCOSoftware/bw6-plugin-maven/releases

## Adding Test Suite

This section assumes you have already added the unit testing for the BW Project in BusinessWorks. Please refer "Adding Unit Tests Assertions" section from https://github.com/TIBCOSoftware/bw6-plugin-maven/wiki/UnitTesting to add unit test to BW Project.

1. Right click on the "Test" Folder and select "New -> Add Test Suite" option. 
   
   [[images/TestSuite1.jpg]]

2. Provide the name in "Test Suite Name" field in "Test Suite" Wizard.Click "Finish". This Will add Test Suite Editor.

   [[images/TestSuite2.jpg]]
   

3. Open the "Test Suite" Editor 

   [[images/TestSuite3.jpg]]
  
4. To add Test Cases, Click on "Add" button. Select the test case which you want to add in Test Suite.Click "Ok". User can select multiple test cases by clicking the Ctrl+select key.

   [[images/TestSuite4.jpg]]
   
5. To remove the test case, select the test case and click on "Remove" button.

   [[images/TestSuite5.jpg]]
   
## Running Test Suite

1. To run the Test Suite, use property "testSuiteName" to pass the test suite name while running the "test" goal.
<br>Command -
<br> `test -DtestSuiteName=<Test Suite Name>`
<br> Example -
<br> `test -DtestSuiteName=ActivityAssertionTestSuite.bwts`       
		
   User can Run mutiple test suite in sequence by proving the Test Suite names seperate by "/".
   <br>Command : 
   <br>`test -DtestSuiteName=<Test Suite Name 1>/<Test Suite Name 2>`
   <br> Example :
   <br>`test -DtestSuiteName=ActivityAssertionTestSuite.bwts/FaultTestSuite.bwts`


   [[images/TestSuite6.jpg]]
   

