# **Steps for basic CI/CD using Jenkins**

##  **Introduction**

This wiki page provide instructions to run CI/CD using Jenkins for BW Unit test Projects

## **Prerequisites**
•        Apche Maven: https://maven.apache.org/download.cgi>
<br>•        BusinessWorks Installer 
<br>•        BusinessWorks Maven Plugin – https://github.com/TIBCOSoftware/bw6-plugin-maven/releases 

All Prerequisites should be installed on the same machine where the Jenkins is running.



## **Step 1 – Adding Plugins:**

1. Go to Jenkins Dashboard ->Manage Jenkins ->Manage plugins ->Available. Download below two plugins.
<br>a) Maven Integration 
<br>b) Git Plugin

## **Step 2- Build maven Project**
1. Go to Jenkins Dashboard -> New Item -> Choose name for the Maven Project (e.g. BWSampleProject)

[[images/Jenkins1.jpg]]

2. On Configure page , set the following:
<br>a) In General Section, Add the description for your project if needed
<br>b) In Source Code Management Section, select Git option and add the gihub repository URl where your BW project is present

[[images/Jenkins2.jpg]]

c) In Build Section,provide the value of Root POM and In Goals and options provide the maven goal which you want to execute.
User can pass the environment variables like -Dmaven.repo.local=C:\Users\$username\.m2\repository so that Jenkins will refer to user local .m2 repository where all the dependencies are present.

[[images/Jenkins3.jpg]]
3. Apply and save
<br>4.  Go to Project Window and Click ‘Build Now’.