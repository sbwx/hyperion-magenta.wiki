## Network Topology
The system is based on a star topology, where peripheral nodes (mobile and ultrasonic nodes) transmit and/or receive data wirelessly to/from a base node through BLE in iBeacon packet format. All communication is wireless and connectionless, utilising periodic advertisement updates and passive scanning.

## Communication Protocol
All nodes utilise BLE iBeacon advertisements to transmit data. The iBeacon payload format includes the iBeacon prefix, UUID, Major and Minor fields and TX power. All data to be transmitted between nodes will be encoded within the major and minor fields of the iBeacon packet.

## Mobile Node
The mobile node will receive incoming iBeacon data from specified iBeacons utilising MAC address based filtering. The mobile node will advertise the RSSI data from the 3 iBeacons to the base node in iBeacon packet format to be trilaterated for localisation. The mobile node will also advertise the accelerometer readings at set intervals for another method of localisation. All these readings will be encoded within the major and minor fields of the outgoing iBeacon packets.

## Ultrasonic Nodes
The ultrasonic nodes will be 3 fixed nodes that measure the distance to the player holding the mobile node using ultrasonic ranging. The distances will also be advertised to the base node in iBeacon packet format, with the data encoded in the major and minor fields.

## Base Node
The base node will passively scan for BLE advertisements from the other nodes, using MAC address based filtering. It parses and extracts the received data and performs all necessary processing such as RSSI position estimates and sensor fusion. The base node also handles all of the game logic. Once the data is extracted and the game state is known, the base node will update its advertisement data to be read and displayed by the statistics node (M5 Core2). The base node will encode the game score, combo level, x-position and temperature within the major and minor fields.

## Statistics Node
The statistics node will passively scan for BLE advertisements, filter by MAC address, and extract data from the base node advertisement. The statistics node will then display the player's score, combo level, position along the x-axis and temperature on the LVGL display.

## Message Protocol Diagram
![image](https://github.com/user-attachments/assets/35473d39-e6bd-4177-8116-ab70465362d0)