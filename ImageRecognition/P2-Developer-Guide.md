# Image Recognition (Micro-Service) Developer Guide

## Introduction
This page explains the design and development of the image recognition micro-service created by team P2. 

## Contents
* [Deployment](#deployment)
* [Configuration Manual](#configuration)
* [Technical Documentation](#techdocs)
* [Diagrams](#diagrams)
* [Dependencies](#dependencies)

<a name="deployment"></a>

## Deployment

The micro-service was developed as a Maven Java application that uses the OneJar library to create a fat jar file containing:
* The jar file for the microservice itself
* A docker file that creates a docker image
* The JSONMessage serialiser library
* The JavaANPR library

[[ImageRecognition/assets/DeploymentDiagram.png]]

<a name="configuration"></a>
## Configuration Manual

<a name="techdocs"></a>
## Technical Documentation

<a name="diagrams"></a>
## Diagrams
- Usecases 
[[ImageRecognition/assets/RobustnessDiagram.png]]
- Sequence 

<a name="dependencies"></a>
## Dependencies

<a name="javaANPR"></a>
### Java ANPR