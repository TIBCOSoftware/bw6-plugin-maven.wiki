# Steps for EAR deployment with the config file
--------------------------------------------------------------
## PREREQUISITES

The Dummy POM file, Config file should be present on EAR file location.
The sample of the config file and dummy POM file are :
[Sample Config File](C:/Users/sdarekar/Downloads/configFile "Sample Config File")
[Dummy POM File](C:/Users/sdarekar/Downloads/DummyPom "Dummy POM File")

### STEPS FOR DEPLOYING THE EAR FILE OF ENTERPRISE APPLICATION

a. Open the Terminal from the path containing EAR file, config file, and dummy POM file. Let's assume the path is \EAR.

b. Execute the following goal by providing EAR file location and config file location

>mvn com.tibco.plugins:bw6-maven-plugin:bwdeployer -DearLocation="\EAR" -DdeploymentConfigfile="\EAR\configFile.txt"

c. This will deploy the EAR file successfully.


There are platform-specific deployment goals for Docker, Kubernetes/Openshift and PCF, which are explained in detail in the platform-specific articles referenced by the links above.