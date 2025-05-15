## Required Sensors
The sensors that will be used for the project are:
1. Ultrasonic Sensors
2. Accelerometer
3. Temperature Sensor

## Ultrasonic Sensor Integration
Three ultrasonic sensors will be placed, with the player in the centre of the grid, to the player's left, right and back. The sensors to the player's right and left will provide the position of the player on the x-axis, while the sensor to the player's back will be used to detect the player's presence in the centre of the x-axis, providing a more accurate reading as the data can be fused.

## Accelerometer Integration
The on-board accelerometer on the Thingy:52 will be used as another source of localisation. The acceleration of the mobile node (Thingy:52) will be double integrated with respect to time to estimate the player's position on the x-axis. The integration will be approximated by taking the acceleration at set intervals, and multiplying the difference in acceleration between the start and end by the interval in seconds twice.

## Localisation
The localisation will utilise the RSSI readings from 2 nodes either side of the player, as well as the ultrasonic sensors and the accelerometer. These readings will be fused together through a Kalman filter. 