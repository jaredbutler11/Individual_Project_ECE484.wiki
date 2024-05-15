# OLED Scoreboard

## Introduction
For this project, I made a scoreboard and scoring system for the pinball machine. This included an OLED screen, an Arduino, a break beam sensor, and an IR sensor.

### How It Works
The state will count down from 5 seconds then the user launches the ball. The score will start counting up while the game is being played. If the ball crosses the IR sensor, which is behind the paddles, then the game will be over. The scoreboard will display a game over the screen with a 10-second countdown before starting a new 5-second pre-game countdown. While the game is being played, if the user makes it through the holes on the top then the score gets a 2x multiplier. 
  
A finite state machine coded in Arduino to track all the states.
This code starts by reading the sensors and starting the timers.
```
// read the state of the sensors
  sensorState = digitalRead(SENSORPIN);
  gameEndSensorState = digitalRead(GAME_END_SENSORPIN);

  unsigned long currentTime = millis();
  unsigned long elapsedTime = currentTime - countdownStartTime;
``` 
Here is a check to see if the countdown is done to start the game then checks if the break beam sensor is broken. If it is then add 2x to the score. If not then keep continuing in the loop.
```
  // check if the countdown is done
  if (!gameStarted && elapsedTime >= countdownDuration) {
    ...
  }

  // check if the sensor beam is broken
  if (sensorState == LOW && gameStarted) {
    if (!jackpotReached) {
      ...
    }
  } else {
    if (jackpotReached && millis() - lastJackpotTime >= 5000) {
      ...
    }
  }
```
This block checks to see if the IR sensor has been triggered. If it is, the game over screen will be displayed and a 10-second countdown will begin. After the countdown, a new game will start after 5 seconds. UpdateScreen is called here and calls a helper method that handles all screen responsibilities.
```
  // check if the game end sensor beam is broken
  if (gameEndSensorState == LOW) {
    if (jackpotReached) {
      ...
    } else {
      ...
    }
  }

  // Update the score every 0.1 seconds if not in jackpot pause or game over, and game has started
  if (millis() - lastScoreUpdate >= 100 && !jackpotReached && !gameOver && gameStarted) {
    score++;
    lastScoreUpdate = millis();
  }

  // Update the scoreboard or display countdown
  updateDisplay();

  lastState = sensorState;
```
### Cost
OLED Screen - $6.99 (1)
Break Beam Sensor - $3.54 (1)
IR Sensor - $9.99 (2)


### Youtube Link
https://www.youtube.com/shorts/_XN6GvY_ujE

### Photos
https://github.com/jaredbutler11/Individual_Project_ECE484/blob/main/IMG_2622.JPG
https://github.com/jaredbutler11/Individual_Project_ECE484/blob/main/IMG_2706.JPG
