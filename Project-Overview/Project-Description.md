Hyperion-Magenta is a demonstration of sensor fusion and localisation through a fun and interactive gameplay experience. It utilises BLE RSSI ranging as well as sensor fusion with an accelerometer and ultrasonic sensors to ensure a high level of accuracy in localising the player within a 3mx4m grid.

The game will consist of gameplay elements from the popular series 'Guitar Heros' and 'Piano Tiles'.


an autonomous environmental data-logging platform built on an RC car. It features a mobile sensing node (Nordic Thingy:52) that navigates through an environment while collecting real-time environmental and motion data — including RSSI to nearby iBeacons, temperature, humidity, and acceleration.

The collected data is wirelessly transmitted to a base node which forwards the information to a web dashboard for real-time monitoring. The dashboard displays key metrics such as peak and average values for each sensor stream.

A heatmap is generated and displayed on a remote visualiser (M5 Core2) using the same wirelessly transmitted data, providing an overview of environmental conditions.

## Key Performance Indicators (KPIs)
1. **Accurate Localisation** - The mobile node should be localised within ±1m accuracy utilising a Kalman filter in order to ensure a smooth gameplay experience. 
2. **Player Movement Response Time** - The game should respond quickly to a user moving (>1Hz). This ensures that the game remains playable even at higher speeds.
3. **Fast Matrix Update Rate** - The RGB Matrix should update quickly (>2Hz) to ensure that the game is rendered accurately for the current game state.
4. **Sound** - The speaker should play a note every tile tile is successfully hit, this will result in a melody being played throughout the game. In addition to this, the speaker should provide feedback to the player when they do not correctly hit the tile, by playing an incorrect note. 
5. **Web Dashboard** - The web dashboard should present up to date statistics on the acceleration, the RSSI values, the current score, the current temperature and the current combo value within 1Hz refresh rate.
6. **Enjoyable Gameplay** - The gameplay must be engaging and fun for the user to ensure they get the most out of their experience.