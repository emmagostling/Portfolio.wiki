# Project Design

The solution includes a combination of mechanical systems, electronic hardware, software and firmware, each interacting with the other to run a series of tests on the module. Additionally, the software interacts with the enterprise server to update the database for all passing modules.

![CT3680 Delay Module](https://github.com/emmagostling/Portfolio/blob/main/images/solution.png)

### Mechanical Design
A mechanical test fixture is used to hold the module in place on the test platform PCB and make reliable connections with all 48 electrical pins of the module. The fixture was developed as a 3D design using Sketchup, and manufactured with a 3D printer. Several iterations were made to refine the mechanical operation of the fixture.

![CT3680 Delay Module](https://github.com/emmagostling/Portfolio/blob/main/images/testFixture.png)

Requirements for this design included the ability to easily and safely insert and remove the module from the fixture. This was accomplished using spring-loaded connector pins which secure the module in place (snap-in) and also provide reliable electrical contact. A mechanical lever system was developed to remove the module from the fixture without risk of damage by forcing the module straight up out of the spring loaded connector pins.

### Electronic Hardware Design:

To automate the testing of both digital and analog systems it was necessary to design various circuits to interface the CT3680 module with a microcontroller which could then orchestrate specific tests by applying input test signals to the module, and reading output signals. These circuits included:

-	Digital to analog converters
-	Power management systems
-	Current consumption measurement
-	Audio (analog) signal routing
-	Signal generation
-	Signal detection
-	Hosting of the microcontroller
-	Test points for debugging hardware and firmware
-	Connectors for external signal sources and the PC running the test application
-	LCD display

Each of these circuits was prototyped and then incorporated into a single printed circuit board design. The PCB was manufactured and populated (soldered) with the required components, tested, and debugged.

![CT3680 Delay Module](https://github.com/emmagostling/Portfolio/blob/main/images/PCB.png)

### Firmware Design:

The firmware runs on an Arduino-based microcontroller hosted on the test platform PCB, and implements the code for each of the individual testing steps. Based on commands received from the PC, the microcontroller sends out electrical signals across the PCB and processes the results, returning pass/fail response messages back to the PC via the USB port.

The firmware was written in C/C++ using the Sloeber (Eclipse-based) development platform, Github for version control, and various open source libraries for management of the USB interface, LCD, and other utility functions.

The following is a typical 'verify' function in the firmware used to validate a specific feature of the module. This verify function tests the module's ability to switch between 4 different sampling rates.

<img width="680" height="770" alt="image" src="https://github.com/user-attachments/assets/28204892-959c-46cd-91be-5f11a5af8e01" />

### Application Software Design

![CT3680 Delay Module](https://github.com/emmagostling/Portfolio/blob/main/images/architecture.png)

The application software consists of a web-based UI and Java servlets running in a Tomcat web container. This infrastructure runs on a local PC inside the Cabintech corporate VPN. This application is not exposed to the public internet.
The UI allows for automated testing as well as manual testing, and sends API requests to the Tomcat servlets to run the various testing procedures. The servlets send commands for each of these tests over the USB port to the microcontroller which coordinates the electrical signal testing.

The application software is written in Java (servlets) and HTML/CSS/JavaScript (web browser) using the Eclipse IDE and GitHub for version control. The servlets provide the connection between the browser-based user interface and the USB interface to the microcontroller and implement the logic for running the automated test sequences. Asynchronous servlets provide real-time updates to the web UI for long running operations. Additional servlets act as a proxy to the secure Cabintech web APIs hosted in AWS. Those APIs are used to update the corporate back-end system to track module registrations and stock counts.

The following is a snippet of code from a key Java servlet (**RunTests.java**) which implements the sequencing of automated testing. For each test in the sequence it defines starting and ending estimated time (for the UI progress indicator) and sends them on an asynchronous stream to the JavaScript running in the browser. It then executes the test via the USB port (encapsulated in the _performTest()_ function), and finally sends the results of the test on the same asynchronous connection.

<img width="945" height="515" alt="image" src="https://github.com/user-attachments/assets/14bd2d4b-ba97-4e8f-a36c-7070fca856b5" />

### UI Design

The UI itself is relatively minimal, and was designed with the intention of being quick and easy to use. Users will be performing the same basic task hundreds of times, so the less they have to click around within the UI the better. There are only two pages, the auto-testing page and the manual testing page. The auto-testing page has a few pre/post-test checkbox options and displays the progress status on the right, indicating how much of the testing sequence has been completed.

The UI was designed with HTML, CSS, and Javascript to manage UI state and interact with servlets running in the local Tomcat instance.

The following is a snippet of JavaScript code that draws the circular pie chart of automated test progress.
<img width="853" height="832" alt="image" src="https://github.com/user-attachments/assets/d5522a1c-57bc-40e7-a5bb-806eb7c71197" />


