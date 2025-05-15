Hyperion-Magenta is a demonstration of sensor fusion and localisation through a fun and interactive gameplay experience. It utilises BLE RSSI ranging as well as sensor fusion with an accelerometer and ultrasonic sensors to ensure a high level of accuracy in localising the player within a 3m x 4m grid.

The game will consist of gameplay elements from the popular series 'Guitar Hero' and 'Piano Tiles', while incorporating physical movement and gestures in order to successfully hit notes. The game will encourage gamers to get more fit through physical exercise while doing what they love most.

A RGB Matrix will be used to visualise the game (i.e. the tiles and the player's area), in addition to this, an M5 will display the players current statistics. A web dashboard will also be used to show visualisations of the data displayed on the M5, as well as other information pertinent to the operation of the localisation system (RSSI values and acceleration).

## Deliverables
The main deliverables of Hyperion-Magenta are:
* An RGB Matrix driver used to render the game
* An accurate localisation system (within ±1m) using RSSI, ultrasonic and accelerometer readings
* A sound system using an I2S speaker
* An M5 Core2 based viewer for current game status
* A web dashboard for visualising data
* A working game

## Key Performance Indicators (KPIs)
1. **Accurate Localisation** - The mobile node should be localised within ±1m accuracy utilising a Kalman filter in order to ensure a smooth gameplay experience. 
2. **Player Movement Response Time** - The game should respond quickly to a user moving (>1Hz). This ensures that the game remains playable even at higher speeds.
3. **Fast Matrix Update Rate** - The RGB Matrix should update quickly (>2Hz) to ensure that the game is rendered accurately for the current game state.
4. **Sound** - The speaker should play a note every tile tile is successfully hit, this will result in a melody being played throughout the game. In addition to this, the speaker should provide feedback to the player when they do not correctly hit the tile, by playing an incorrect note. 
5. **Web Dashboard** - The web dashboard should present up to date statistics on the acceleration, the RSSI values, the current score, the current temperature and the current combo value within 1Hz refresh rate.
6. **Enjoyable Gameplay** - The gameplay must be engaging and fun for the user to ensure they get the most out of their experience.