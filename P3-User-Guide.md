# Introduction

The P3 receives a JMS message from P2 and sends a message to the broker. The microservice calculates the price to be chargedbased on the entry and exit of the vehicles. It must be ensured that the prices can change depending on the day. Exceptions are also found, an example would be that a car is detected when entering but not recognized when exiting because it is towed on a trailer.

# Contracts

## P2-Image Recognition >> P3-Reconcile Charging
We get the license plates from P2 with the time stamp and the camera that took the picture.

<br>Queue name: p2ImageRecognition<br>
Message:<br>
The message consists of a JSON object.

{<br>
<p>"uuid": "123e4567-e89b-12d3-a456-556642440000",</p>
<p>"cameraId": 1,</p>
<p>"timestamp": "2020-11-05T17:24:30.000+00:00",</p>
<p>"numberplate": "PP587AO",</p>
<p>"photo": ""</p>
}
<br>
uuid: is the universal unique identifier for the image in the P1 database<br>
cameraId: is the origimatin cameras uinique ID number.<br>
timestamp: is the ISO-8601 stadard.<br>
numberplate: will be the recognised numberplate add by p2.<br>
photo: is the base64 encoded image.<br>

## P3-Reconcile Charging >> P4-DevOps

{<br>
..<br>
}<br>