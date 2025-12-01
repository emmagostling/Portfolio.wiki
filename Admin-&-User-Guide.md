## Admin Guide
Note this application is designed to be deployed on a local machine inside the corporate VPN for a single user (quality test engineer).

Before deploying the application the following prerequisites must be completed on the local machine:
- Java JDK version 17 or later must be installed
- A current version of the Eclipse IDE must be installed with the embedded Tomcat server (for building the Java servlets and serving the UI over HTTP)
- A current version of the Sloeber IDE must be installed (for building the firmware)

Steps to deploy the application:
1. Clone Java repo and import the project files into Eclipse
1. Build and run the web application in Eclipse with Eclipse hosted Tomcat server (or export WAR file and deploy to any Tomcat server)
1. Clone firmware repo and import the firmware project into Sloeber
1. Build the firmware and install (download) to connected Teensy 4.1 microcontroller over USB cable to the CT3680 Test Platform PCB

## User Guide
- Connect PCB to 5v power supply
- Turn on the PCB power switch
- Open the application UI in a browser (http://localhost/CT3680TestPlatformUI/)
- Insert first module
- Select pre/post-test options as desired
- Click the Start button to run the test sequence, or switch to the manual testing page to run a single test

