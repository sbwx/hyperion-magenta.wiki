## Required Sensors
The sensors that will be used for the project are:
1. Ultrasonic Sensors
2. Accelerometer
3. Temperature Sensor

## Ultrasonic Sensor Integration
Three ultrasonic sensors will be placed, with the player in the centre of the grid, to the player's left, right and back. The sensors to the player's right and left will provide the position of the player on the x-axis, while the sensor to the player's back will be used to detect the player's presence in the centre of the x-axis, providing a more accurate reading as the data can be fused.

## Accelerometer Integration
The on-board accelerometer on the Thingy:52 will be used as another source of localisation. The acceleration of the mobile node (Thingy:52) will be double integrated with respect to time to estimate the player's position on the x-axis. The integration will be approximated by taking the acceleration at set intervals, and multiplying the difference in acceleration between the start and end by the interval in seconds twice.

## Temperature Integration
The on-board temperature sensor on the Thingy:52 will be transmitted from the Thingy:52 to the base node (NRF52840DK) wirelessly through BLE and displayed on a web dashboard. This data will be sent though JSON serially to a PC where it is then uploaded to the dashboard. Serialising the data through JSON allows for easy development of applications in the future which could utilise the temperature sensor to estimate how many calories you have burnt in your current gaming session.

## RSSI Ranging
The mobile node will utilise the incoming RSSI readings from 3 iBeacons positioned at the same points as the ultrasonic nodes. These RSSI readings to the mobile node will be relayed to the base node, where the base node will estimate the distances between the mobile and the iBeacons, and utilise trilateration in order to estimate the player's position along the x-axis.

## Sensor Fusion
The base node will interpret the incoming ultrasonic, accelerometer and RSSI readings, and produce a higher accuracy estimation of the player's position through the fusion of all 3 localisation techniques using a Kalman filter.