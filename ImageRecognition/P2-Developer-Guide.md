# Image Recognition (Micro-Service) Developer Guide

## Introduction
This page explains the design and development of the image recognition micro-service created by team P2.

The Image Recognition micro-service receives JMS (Java Messaging Service) messages from the p1RecieveImages queue on the configured JMS server. Once received the JMS message content is deserialized to an object. The base64 encoded image, in that object, is then sent to the Java ANPR library to extract the number plate. The returned number plate is then added to the object. Then the object is serialized, added to a JMS message, and sent to the p2ImageRecognition topic on the configured JMS server. 

[[assets/System_Diagram.png]]

## Contents
* [Usage](#usage)
* [Design](#design)
* [Deployment](#deployment)
* [Configuration](#configuration)
* [Diagrams](#diagrams)
* [Dependencies](#dependencies)

<a name="usage"></a>
## Usage
The Image Recognition service listens for JMS TextMessages containing JSON objects on a queue `p1ReceivingImages`. These JSON objects contain information about photographs taken of cars entering and exiting the M3 motorway. These messages are processed and sent to the topic `p2ImageRecognition`.

They contain:
- `uuid`: A UUID (universally unique identifier) of the photograph. This is unchanged in the output message.
- `cameraId`: The unique ID of the camera that took the photograph. This is unchanged in the output message.
- `timestamp`: The time the photograph was taken in the ISO-8601 standard format. This is unchanged in the output message.
- `numberplate`: The number plate of the car in the photograph. This will be empty when entering the system, and populated after the service completes it's processing.
- `photo`: A Base64 representation of the JPG photo. This is used to reconstruct the photo for image processing and removed from the output message.
### Sample Input Message
```json
{
    "uuid": "123e4567-e89b-12d3-a456-556642440000",
    "cameraId": 1,
    "timestamp": "2020-11-05T17:24:30.000+00:00",
    "numberplate": "",
    "photo": "/9j/4S/WRXhpZgAASUkqAAgAA..."
}
```
### Sample Output Message
```json
{
    "uuid": "123e4567-e89b-12d3-a456-556642440000",
    "cameraId": 1,
    "timestamp": "2020-11-05T17:24:30.000+00:00",
    "numberplate": "PP587AO",
    "photo": ""
}
```

A message without a valid JSON object string, with missing data, or a photo in which the image processor cannot find a numberplate will instead forward the input message to a topic called `p2imagerecognitionerror`.

More information can be found in the contracts between team P2 and teams [P1](https://github.com/gallenc/solent6Public/blob/main/teamFolders/team2/P1%20Agreement.pdf) and [P3](https://github.com/gallenc/solent6Public/blob/main/teamFolders/team2/P3%20Agreement.pdf).

<a name="design"></a>
## Design
The following use-cases and requirements were decided upon at commencement of the project.

[[assets/UseCaseDiagrams.png]]

### Functional Requirements
1.	Receive messages from P1(Receiving Image Team) queue
2.	Deconstruct the serialised object
3.	Recognise the number plate and add this to the object
4.	Serialise the object with the number plate attached
5.	Send objects in a topic
6.	Scale on high traffic

### Non-functional Requirements
1.	Tear down on low traffic from P1(Receiving Image Team) based on what is in the queue

The micro-service is implemented using JMS listeners and senders. It uses the [JavaANPR library v1.2.7](#javaanpr)

[[assets/SystemDiagram.png]]

The following robustness diagram shows how the components above interact.

[[assets/RobustnessDiagram.png]]

<a name="deployment"></a>
## Deployment

The micro-service was developed as a Maven Java application that uses the OneJar library to create a fat jar containing:
* The jar file for the microservice itself
* [The JSONMessage serialiser library](https://github.com/gallenc/solent6Public/tree/p2-imrec/mainProject/parent/commonartifacts/JSONMessage)
* [The JavaANPR library](https://mvnrepository.com/artifact/net.sf.javaanpr/javaanpr)
* Other dependencies

A [dockerfile](https://github.com/gallenc/solent6Public/blob/p2-imrec/mainProject/parent/imagerecognition/platerecognition/docker/Dockerfile) is included that can be used to create a Docker image for running the project as a container. The image is based on a [CentOS image with OpenJDK-11](https://hub.docker.com/r/fabric8/java-centos-openjdk11-jdk). The dockerfile simply copies the OneJar archive into the image.

[[assets/DockerComposeDiagram.png]]

[[assets/DeploymentDiagram.png]]

<a name="configuration"></a>
## Configuration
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

<a name="javaanpr"></a>
## JavaANPR
This library has been chosen for the number plate recognition part of the P2 Image recognition micro-service. It uses a neural network to identify characters on number plates from photographs. 

This library was chosen as it was available in Java and was lightweight and simple to implement. It also included a number of example images that could be used for testing.

### More information 
[Sourceforge site for JavaANPR](http://javaanpr.sourceforge.net/)

[GitHub repo for JavaANPR](https://github.com/oskopek/javaanpr)

[Maven Central repo for JavaANPR](https://mvnrepository.com/artifact/net.sf.javaanpr/javaanpr)