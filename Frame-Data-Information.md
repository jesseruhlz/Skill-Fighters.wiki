# Game Mechanics

This section is dedicated to going into depth on how the attacks and movement animations and mechanics should work. This includes a time movement system and a hitbox spawning system that intertwine. Lets start with the time system.

## Frame System 

Most videogames can run at any framerate, but all fighting games run at 60fps. This is because there are constant moments where specific interpolation on timing is key to the experience. For this reason, it would be best to have a game run at 60fps, and all movement and attacks would adhere to a certain number of startup/endlag frames. Any type of action should be a commitment, so there is always an amount of frames before and after committing to any action.

### Basic Movement

The lag for starting a jump is called jumpsquat, and the lag for landing after a jump is called landing lag. There is also lag associated with a dash if we include a short dash mechanic.
* Jumpsquat lag - 4 frames prelag
* Landing lag - 8 frames postlag
* Dash lag - 0 frames prelag
* Dash end lag - 8 frames postlag

## Attacks

Each attack should spawn in a hitbox. As they currently are, each player is represented as a square in-game, and attacks are triggered

