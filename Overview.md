# Project Overview

This project was developed to detect manufacturing defects in the [CT3680 audio delay module](https://cabintechglobal.com/ct3680). The CT3680 was designed by Cabintech Global LLC for use in musical equipment such as guitar pedals and synthesizers to create various audio effects. 

![CT3680 Delay Module](https://github.com/emmagostling/Portfolio/blob/main/images/CT3680.jpg)

Prior to shipping to customers, all newly manufactured modules must be tested for manufacturing defects. This includes short circuits, open circuits, and defective or missing components. 

> [!NOTE]
> ### Background
> Previously a series of manual tests were used to find defects, including validation of current flow, control voltages, option inputs, program inputs, sampling rates, tap tempo, audio passthrough and delay line memory. The manual testing process took up to 10 minutes per module to complete. When processing incoming shipments of 1000 modules at a time, testing could take weeks to accomplish. Additionally, the process was prone to human error. This project, the **“CT3680 Automated Testing Platform”** was designed to automate the testing process to improve the efficiency and reliability of hardware testing.

There were many significant challenges in this project ranging from mechanical requirements, complex use of both digital and analog signal processing, validation of a wide range of possible manufacturing defects, and interacting with existing web service APIs in the Cabintech corporate cloud. It was also required that a user interface be developed that would allow for efficient and reliable testing of hundreds of modules in a short period of time.
The project development encompassed a wide range of technologies including 3D design and printing, electronic circuit design, printed circuit board development, and software at multiple levels in the system (firmware running on a microcontroller, Java servlets and HTML/CSS running in a local Tomcat webserver, JavaScript UI management, and interfacing with secure web service APIs in the Cabintech corporate cloud).

## Project Results
All the requirements of this project were met and the system is in active use by Cabintech Global for production devices. 

<img width="2432" height="546" alt="image" src="https://github.com/user-attachments/assets/f2c0a28e-adc4-40c6-9007-7d5629c6e48f" />

Testing time was reduced from 10 minutes to 1 minute per module, a 10X reduction that will save 150 work hours for every 1000 modules tested. Integration with the corporate back-end systems has enabled more accurate stock management and makes modules available for sale as soon as they have completed testing without any additional manual data entry. We expect this platform to serve as the basis for more advanced testing including functional testing of new module features as they are developed.
