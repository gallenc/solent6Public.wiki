## Introduction
The User Onboarding and Billing micro-service receives JSON objects from the P3 team (Reconcile Charging) on the configured JMS server. When we get a new message we deserializing to a Charging Record object and save it in the database. Those Charging Records are then used to make invoices, which are made available to the users through our webservice. Invoices are allocated to user by searching for the account with a car with the same number plate as the one recieved in the JMS message.


## Contents
* [Configuration Manual](#configuration)
* [Contracts](#contracts)
* [Diagrams](#diagrams)
* [Testing](#testing)
* [Dependencies](#dependencies)


<a name="configuration"></a>
## Configuration Manual


<a name="contracts"></a>
## Contracts
Below is the contract negotiated between P3 Reconcile Charging and P5/6 User Onboarding and BIlling. 
### P3 and P5 Contract
https://github.com/gallenc/solent6Public/blob/p5/teamFolders/team5/JMS_P3_P5.pdf


<a name="diagrams"></a>
## Diagrams


<a name="testing"></a>
## Testing
Our current test plan can be accessed here:
https://github.com/gallenc/solent6Public/blob/p5/teamFolders/team5/Test%20Plan.docx


<a name="dependencies"></a>
## Dependencies
### devops-bom
This dependency has been added to allow for the inclusion of any global dependencies. The bill of materials (BOM) can be found at the following link: https://github.com/gallenc/solent6Public/blob/devel/mainProject/parent/bom/pom.xml