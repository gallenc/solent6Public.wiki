### Introduction: 
#### JSONMessage is a Java object class containing the functionality to create a JSONMessage object along with the serilisation and deserilsation of that object. There is also functionality to turn the photo string attribute into an image and convert it back again. 
#
### Class Diagram
![Class Diagram](https://github.com/gallenc/solent6Public/blob/main/teamFolders/team2/Documentation/JSONMessageClass-ClassDiagram.png)
#
### Introduction: 
#### JSONMessage is a Java object class containing the functionality to create a JSONMessage object along with the serilisation and deserilsation of that object. There is also functionality to turn the photo string attribute into an image and convert it back again. 
#
### Uses:
#### The purpose of this class is to handle all the information of a photo that has been taken by a camera. The class diagram shows the attributes along with its functions. This project has been placed in the common artifacts folder so that it can be used by any team. 
#
### Dependencies
#### A few extra dependencies have been added to this project which are explained below.
* #### Jackson 
  - This is included within the proejct to parse the JSON in the object.
* #### Junit
  - This has been added for the testing of the class within the test class. 
* #### javax.xml.bind
  - This has been added for the base64 DatatypeConverter 
#### [Jackson Dependency](https://github.com/FasterXML/jackson-databind)
#### [Junit Dependency](https://github.com/junit-team/junit4)
#### [Javax Dependency](https://docs.oracle.com/javase/8/docs/api/javax/xml/bind/package-summary.html)
#
### Methods:
#### Within the class there are getters and setters for each of the attributes. Explained below are the additional methods to add extra functionality.  
* ### toJson()
  * Converts JSONMessage Object to a JSON string and returns the string
* ### imageFromString()
  * #### Reads in a string of bytes to an input stream and returns an image. Will be used to get the image to put into the image Converter
* ### convertImageToString()
  * #### Takes the actual image and uses ImageIO and DatatypeConverter to turn it into a base64 string that can be used in the JSON
#




