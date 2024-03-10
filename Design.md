### Design
Each level has the same layout, however, they increase periodically in difficulty (increasing the speed of the ghosts for example).
This non-violent game created an era when video games were based around violence to appeal to a female audience that wasn't in the video game market.
It doesn't really have a narrative background other than Pac-Man having to eat every dot on every level while the relentless ghosts chase him.

## Gameplay:

The only controls for the player are the movement arrows to control the direction of the movement of Pac-Man through the maze, though he cannot stop moving except when hitting a dead end.
A level ends when eating every dot and the game ends when Pac-Man is touched by a ghost.

***

## Elements of the game:

* Power-Ups: allow Pac-Man to eat the ghost for a short period of time. 
* Pellets: grant points when eating them. If the player eats them all, the level ends. 
* Fruits: grant more points to the player when eating them.
* Stage: The screen is divided in a 28x36 grid, each tile is 8x8 pixels.

***

## Characters:

* Pac-Man: main character controlled by the player that aims to eat every point and booster on the map while scaping from the ghosts.
* Blinky (red ghost): Blinky directly chases pac-man and hunts him down going to his position when in chase mode. He also increases speed when pac-man has eaten most of the pellets.
* Pinky (pink ghost): This ghost will always go the tile that is four tiles in front of pac-man.
* Inky (cyan ghost): the cyan ghost will make a vector between the red ghost and pac-man and double it, he will go to said tile.
* Clyde (orange ghost): Clyde will follow pac-man like Blinky, but when in a distance of 8 tiles of pack man he will go back to its corner (bottom left)

## Ghosts behavior:
Ghosts follow a strict set of rules that are used for their decision making process and have a set of modes that change how they act.
* Ghosts will never change to the opposite direction they are currently facing unless they change from chase to scatter mode or vice versa.
* The ghots are slower on the tunnels at the sides of the stage.
* When in scatter mode the ghosts will have as target a tile outside oif the playable stage and will never reach it.
# Ghosts modes:
* Chase mode: Ghosts follow thier designated behaviour explained in the characters section.
* Scatter mode: every 20 seconds the ghosts will change from chase mode to scatter mode for some seconds following a cycle described by:
1. Scatter for 7 seconds, then Chase for 20 seconds.
2. Scatter for 7 seconds, then Chase for 20 seconds.
3. Scatter for 5 seconds, then Chase for 20 seconds.
4. Scatter for 5 seconds, then switch to Chase mode permanently.
When in scatter mode ghosts will go to their designated corners: Blinky (top left), Pinky(top tight), Inky (bottom right) and Clyde(bottom left).
* Scared mode: Only possible when pac-man eats a power pellet, the ghosts will start running in random directions excluding turning back and will have a blue colour. In addition pack-man is able to eat them in this state in order to earn extra points. When eaten the ghosts will go to their home and continue the chase or scatter as normal once they reach it. The timer is paused during this mode.
