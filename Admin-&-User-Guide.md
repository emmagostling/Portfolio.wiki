## Admin Guide
Note this application is designed to be deployed on a local machine inside the corporate VPN for a single user (quality test engineer) on a single machine.

Before deploying the application the following prerequisites must be completed on the local machine:
- A Java JDK version 17 or later must be installed
- A current version of the Eclipse IDE must be installed with the embedded Tomcat server (for building the Java servlets and serving the UI over HTTP)
- A current version of the Sloeber IDE must be installed (for building the firmware)

Steps to deploy the application:
1. abc
1. def
1. jeg 
Overview of deployment and prerequisites (e.g. Tomcat installation, JDK, etc)
- Clone Java repo, import into Eclipse
- Build and run in Eclipse with Eclipse hosted Tomcat server
   * Or export WAR file and deploy to any Tomcat server
- Clone firmware repo
- Import to Sloeber
- Build and install to connected Teensy 4.1 microcontroller

## User Guide
-	Connect PC and PCB using USB cable
-	Connect PCB to 5v power supply
-	Turn on the PCB power switch
-	Open the application (http://localhost...)
-	Insert first module
-	Select pre/post-test options as desired
-	Click the Start button or switch to the manual testing page
