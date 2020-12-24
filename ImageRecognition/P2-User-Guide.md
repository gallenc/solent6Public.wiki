## Introduction
The Image Recognition micro-service receives JMS (Java Messaging Service) messages from the p1RecieveImages queue on the configured JMS server. Once received the JMS message content is deserialized to an object. The base64 encoded image, in that object, is then sent to the Java ANPR library to extract the number plate. The returned number plate is then added to the object. Then the object is serialized, added to a JMS message, and sent to the p2ImageRecognition topic on the configured JMS server. 


## Contents
* [Configuration Manual](#configuration)
* [Contracts](#contracts)
* [Diagrams](#diagrams)
* [Testing](#testing)
* [Dependencies](#dependencies)


<a name="configuration"></a>
## Configuration Manual
The JMS server information can be configured through the `system.properties` file. The default configurations are:
```properties
# The url of the ActiveMQ broker that manages the input queue and output topics 
jms.url = tcp://activemq:61616

# The username and password used to connect to the broker
jms.username = username
jms.password = password
```

These options can be changed by replacing the file `/deployments/system.properties` in the platerecognition container.

This can be achieved through the following docker command:
```
docker cp /path/to/new/system.properties CONTAINER_ID:/deployments/system.properties
``` 

<a name="contracts"></a>
## Contracts
Below are the two contracts one negotiated between P2 Image Recognition and P1 Image Receiving. The other between P2 Image Recognition and P3 Reconcile Charging Exit.
### P2 and P1 Contract
https://github.com/gallenc/solent6Public/blob/main/teamFolders/team2/P1%20Agreement.pdf
### P2 and P3 Contract
https://github.com/gallenc/solent6Public/blob/main/teamFolders/team2/P3%20Agreement.pdf


<a name="diagrams"></a>
## Diagrams
### Message Diagram
This diagram shows the content and flow of JMS messages in and out of the image recognition micro service.
[[assets/messageDiagram.png]]
### Flow Diagram
This diagram shows the flow of JMS messages thought the image recognition micro service.
[[assets/SystemDiagram.png]]


<a name="testing"></a>
## Testing
If you would like to test that the image recognition microservice is working you can spin up the test harness and ActiveMQ server using the Docker Compose file here: https://github.com/gallenc/solent6Public/blob/devel/mainProject/parent/imagerecognition/platerecognition/docker/docker-compose.yml This runs some of the tests found in the test plan here: https://github.com/gallenc/solent6Public/blob/main/teamFolders/team2/Documentation/Test%20Plan.pdf 
The diagram below shows how the Docker Compose file works.

[[assets/DockerComposeDiagram.png]]


<a name="dependencies"></a>
## Dependencies
### devops-bom
This dependency has been added to allow for the inclusion of any global dependencies. The bill of materials (BOM) can be found at the following link: https://github.com/gallenc/solent6Public/blob/devel/mainProject/parent/bom/pom.xml
### net.sf.javaanpr (Version 1.2.7) 
This library has been chosen for the number plate recognition part of the P2 Image recognition micro-service. For more information about the library please visit this link: https://mvnrepository.com/artifact/net.sf.javaanpr/javaanpr