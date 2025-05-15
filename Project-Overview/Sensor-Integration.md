## Required Sensors
The sensors that will be used for the project are:
1. Ultrasonic Sensors
2. Accelerometer
3. Temperature Sensor

## How the sensors will be used
The ultrasonic sensors will be positioned perpendicular 
The sensors will be used to localise the player and to measure the ambient temperature.

## Localisation
The localisation will utilise the RSSI readings from 2 nodes either side of the player, as well as the ultrasonic sensors and the accelerometer. These readings will be fused together through a Kalman filter. 