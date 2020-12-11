# Image Recognition (Micro-Service) Developer Guide

## Introduction
This page explains the design and development of the image recognition micro-service created by team P2.

The Image Recognition micro-service receives JMS (Java Messaging Service) messages from the p1RecieveImages queue on the configured JMS server. Once received the JMS message content is deserialized to an object. The base64 encoded image, in that object, is then sent to the Java ANPR library to extract the number plate. The returned number plate is then added to the object. Then the object is serialized, added to a JMS message, and sent to the p2ImageRecognition topic on the configured JMS server. 

[[assets/DeploymentDiagram.png]]

## Contents
* [Deployment](#deployment)
* [Configuration Manual](#configuration)
* [Technical Documentation](#techdocs)
* [Diagrams](#diagrams)
* [Dependencies](#dependencies)

## Design
The micro-service is implemented using JMS listeners and senders.

[[assets/SystemDiagram.png]]

<a name="deployment"></a>
## Deployment

The micro-service was developed as a Maven Java application that uses the OneJar library to create a fat jar containing:
* The jar file for the microservice itself
* [The JSONMessage serialiser library](https://github.com/gallenc/solent6Public/tree/p2-imrec/mainProject/parent/commonartifacts/JSONMessage)
* [The JavaANPR library](#javaANPR)
* Other dependencies

A [dockerfile](https://github.com/gallenc/solent6Public/blob/p2-imrec/mainProject/parent/imagerecognition/platerecognition/docker/Dockerfile) is included that can be used to create a Docker image for running the project as a container. The image is based on a [CentOS image with OpenJDK-11](https://hub.docker.com/r/fabric8/java-centos-openjdk11-jdk). The dockerfile simply copies the OneJar archive into the image.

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

<a name="techdocs"></a>
## Technical Documentation

<a name="diagrams"></a>
## Diagrams
- Usecases 
[[assets/RobustnessDiagram.png]]
- Sequance

<a name="dependencies"></a>
## Dependencies

<a name="javaANPR"></a>
### Java ANPR