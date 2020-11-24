# Image Recognition (Micro-Service) User Guide

## Contents
* [Introduction](#introduction)
* [Configuration Manual](#configuration)
* [Contracts](#contracts)
* [Diagrams](#diagrams)
* [Dependencies](#dependencies)

<a name="introduction"></a>
## Introduction
This 
#

<a name="configuration"></a>
## Configuration Manual

#

<a name="contracts"></a>
## Contracts
Below are the two contracts one negotiated between P2 Image Recognition and P1 Image Receiving. The other between P2 Image Recognition and P3 Reconcile Charging Exit.
### P2 and P1 Contract
https://github.com/gallenc/solent6Public/blob/main/teamFolders/team2/P1%20Agreement.pdf
### P2 and P3 Contract
https://github.com/gallenc/solent6Public/blob/main/teamFolders/team2/P3%20Agreement.pdf
#

<a name="diagrams"></a>
## Diagrams
### Message Diagram
This diagram shows the content and flow of JMS messages in and out of the image recognition micro service.
[[assets/messageDiagram.png]]

### Flow Diagram
This diagram shows the flow of JMS messages thought the image recognition micro service.
[[assets/messageDiagram.png]]
#

<a name="dependencies"></a>
## Dependencies
* #### **devops-bom** - This dependency has been added to allow for the inclusion of any global dependencies. The bill of materials (BOM) can be found at the following link: https://github.com/gallenc/solent6Public/blob/devel/mainProject/parent/bom/pom.xml
* #### **net.sf.javaanpr** (Version 1.2.7) - This library has been chosen for the number plate recognition part of the P2 Image recognition micro-service. For more information about the library please visit this link: https://mvnrepository.com/artifact/net.sf.javaanpr/javaanpr
#