### Introduction

### Download

**1. Git Clone the bw6-plugin-maven repository.**

a. Run following from Terminal/Prompt
"_git clone https://github.com/TIBCOSoftware/bw6-plugin-maven_"

**2. Download the Repository as Zip.**

a. Navigate to _https://github.com/TIBCOSoftware/bw6-plugin-maven_

b. Download the Contents as Zip file using the "Download ZIP" link.

c. Extract the Contents to a Local folder.


### Prerequisites

**1. Maven**
Maven should be installed on the Machine.
M2_HOME should be set.
The Maven Executable should be available in the Path.

**2. Java**
Java 1.7 or higher should be installed. 
JAVA_HOME should be set.
java executable should be available in the Path.

**3. BW 6.x should be installed. **

**4. Apache Ant **
This is optional
 
### Installation

a. Go to the Binaries/Installer.
b. Windows Users run install.bat/ For Unix Users run install.sh
c. The Installation will launch the Apache Ant Build and ask for Tibco Home for BW 6.x installation.
d. Provide the TibcoHome location and Enter.
3. The Installation script will run through the complete setup.

### First Steps
a. Open the Studio.

b. Right-Click on the Application project.

c. The Context Menu will show the option _"Generate POM" _

d. Clicking it will launch the POM Generation UI.

e. Enter the details here and Click Finish.

f. The Project will be converted to Maven nature. *Note* The Workspace will index on clicking for the first time and may take some time.

f. Right click on the Application Project, Go to Run options and Click "mvn install"

This will create the BW EAR file and install it to the Domain/AppSpace and start the Application.


### Behind the Scenes

