## Admin Guide
Note this application is designed to be deployed on a local machine inside the corporate VPN for a single user (quality test engineer).

Before deploying the application the following prerequisites must be completed on the local machine:
- Java JDK version 17 or later must be installed
- A current version of the Eclipse IDE must be installed with the embedded Tomcat server (for building the Java servlets and serving the UI over HTTP)
- A current version of the Sloeber IDE must be installed (for building the firmware)

Steps to deploy the application:
1. Clone Java repo and import the project files into Eclipse
1. Build and run the web application in Eclipse with Eclipse hosted Tomcat server. If it is desired to run the application without Eclipse, export a WAR file and deploy the WAR to an external Tomcat server. Note the Tomcat server must run on a PC with a USB connection to the Test Platform PCB.
1. Clone firmware repo and import the firmware project into Sloeber
1. Build the firmware and install (download) to connected Teensy 4.1 microcontroller over USB cable to the CT3680 Test Platform PCB. Once installed on the microcontroller this step does not need to be repeated (it will survive power cycles on the controller).

## User Guide
- Connect PCB to 5v power supply
- Turn on the PCB power switch
- Insure the web application is running (see Admin steps above)
- Open the application UI in a browser (http://localhost/CT3680TestPlatformUI/)
- Insert first module into the test fixture on the Test Platform PCB
- Select pre/post-test options as desired
- Click the Start button to run the test sequence, or switch to the manual testing page to run a single test
- If unexpected results are observed, use the 'View Log' button to see detailed logging information. It may also be useful to consult the Tomcat server logs as well.

