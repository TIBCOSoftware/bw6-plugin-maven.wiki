_**Following properties are available from BW Maven Plugin 2.3.0**_
 # 1. disableMocking 
"disableMocking " is used to disable mocking for all mocked activities of BW Application.
### Values:
     true:  Disable the mocking for all mocked activities from BW application.
     false: Enable the mocking for all mocked activities from BW application.
### Example:
 >mvn test -DdisableMocking=true


<br>This property can be used along with "**test**" and "**site**" goal <br>

 # 2. disableAssertions
"disableAssertions" is used to disable Assertions added for all activities of BW Application.
### Values:
     true:  Assertions will not be run for all activities which are under unit testing from BW application.
     false: Assertions will be run for all activities which are under unit testing from BW application.
### Example:
 >mvn test -DdisableAssertions=true


<br>This property can be used along with "**test**" and "**site**" goal <br>