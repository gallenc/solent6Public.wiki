# Introduction

The P3 receives a JMS message from P2 and sends a message to the broker. The microservice calculates the price to be chargedbased on the entry and exit of the vehicles. It must be ensured that the prices can change depending on the day. Exceptions are also found, an example would be that a car is detected when entering but not recognized when exiting because it is towed on a trailer.

![](https://github.com/gallenc/solent6Public/blob/main/teamFolders/team3/Documentation/structure.png)

# Contracts

## P2-Image Recognition >> P3-Reconcile Charging
We get the license plates from P2 with the time stamp and the camera that took the picture.

Queue name: p2ImageRecognition<br>
Message:<br>
The message consists of a JSON object.

```json
{
   "uuid": "123e4567-e89b-12d3-a456-556642440000",
   "cameraId": 1,
   "timestamp": "2020-11-05T17:24:30.000+00:00",
   "numberplate": "PP587AO",
   "photo": ""
}
```

<br>
uuid: is the universal unique identifier for the image in the P1 database<br>
cameraId: is the origimatin cameras uinique ID number.<br>
timestamp: is the ISO-8601 stadard.<br>
numberplate: will be the recognised numberplate add by p2.<br>
photo: is the base64 encoded image.<br>

## P3-Reconcile Charging >> P6-User Billing
We pass P6 timestamps from the entrance and exit of the vehicle. The price is calculated based on the calculated time between entry and exit.

Queue name: p3ReconcileCharging<br>
Message:<br>
The message consists of a JSON object.
<br>
```json
{
   "entry_camera": "1",
   "entry_time": "2020.11.03.06.43.19",
   "exit_camera": "2",
   "exit_time": "2020.11.03.09.43.19",
   "number_plate": "PP587AO",
   "charge": "25",
   "charge_rate": "5"
}
```