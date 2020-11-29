# Editing Welcome to the Road Traffic Toll System Wiki
The side bar to the right provides easy access to information about each microservice within the system.

## Contents 
* [Problem Statement](#problem)
* [System Explanation](#explanation)
* [System Diagram](#system)
* [Group 1 - Image Capture](#p1)
* [Group 2 - Image Recognition](#p2)
* [Group 3 - Reconcile charging](#p3)
* [Group 4 - Devops](#p4)
* [Group 5 - User Onboarding](#p5)
* [Group 6 - User Billing](#p6)
* [Common Artifacts](#artifacts)
* [Diagrams](#diagrams)

<a name="problem"></a>
## Problem Statement 
- We were asked to create a road traffic camera system that captured images of cars entering and exiting the motorway to generate monthly invoices charging car owners who are registered to use the motorway. The system needs an attached GUI for user functionality.

<a name="explanation"></a>
## System Explanation
- The system created contains a front end GUI. Within that, a login functionality has been implemented where logged in users are able to enter their car, payment and contact details along with viewing and paying bills. The process of calculating bills in starts with the capturing of images of cars, recognising the number plates and tracking their exit. Charging is calculated on exit of the motorway and charges are collated into bills every month. 

<a name="system"></a>
## System Diagram
[[ImageRecognition/assets/System_Diagram.png]]
- The diagram above shows the functionality of the system. The setup cameras begin by taking photos of the cars that enter and exit the motorway. These images are placed into a queue and received by team 1 (Image receiver). The image along with the other information such as camera ID and timestamp are stored within a database through the API created by team one. The information is also sent into a queue which is received by group 2 (Image recognition). The number plate is recognised from the image and added to the object and serialised and sent to a message topic. The message is consumed by group 3 (charge reconciler) so that a charging record can be created. Team 5 (User onboarding) and team 6 (user billing) have been working together to create the GUI for the application. Users are created and stored within a database and information about images can be retrieved from the database created by team 1. All of the code mentioned is packaged separately and uploaded to github where they can be reviewed and uploaded to the JFROG server and run using docker compose which is all managed by group 4 (devops).
<a name="p1"></a>
## Group 1 - Image Capture
  - [[P1-User-Guide]]
  - [[P1-Developer-Guide]]

<a name="p2"></a>
## Group 2 - Image Recognition
  - [[P2-User-Guide]]
  - [[P2-Developer-Guide]]

<a name="p3"></a>
## Group 3 - Reconcile charging
  - [[P3-User-Guide]]
  - [[P3-Developer-Guide]]

<a name="p4"></a>
## Group 4 - Devops
  - [[Git-Flow-Diagram]]
  - [[Pull-Request-Automated-Testing-Structure]]
  - [[Pull-Request-Documentation]]
  - [[YAML-Scripts]]
  - [[Building-a-Maven-Project-Locally]]
  
<a name="p5"></a>
## Group 5 - User Onboarding
  - [[P5-User-Guide]]
  - [[P5-Developer-Guide]]

<a name="p6"></a>
## Group 6 - User Billing
  - [[P6-User-Guide]]
  - [[P6-Developer-Guide]]

<a name="artifacts"></a>
## Common Artifacts 
  - [[JSON-Message]]

<a name="diagrams"></a>
## Project Diagrams