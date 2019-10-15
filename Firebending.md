This page explains the mechanics that govern Firebending in the game.

# Game Constraints
Firebenders can only attack once every second. For this reason, after a punch is released, a down counter is set to 1 second. When the player throws a punch, it only releases fire if the counter is non-positive.

# Bending State - Controlling
To go into the controlling state and spawn fire, a Firebender need only press the grip button. This will create fire that stays right in front of their fist and is always oriented upwards.

# Fire States
Fire will be in a state of `Controlled` or `Flying` to keep track of the interactions detailed below.

# Rules of Attacking
As with all bending types, Earthbenders can launch their attack with a punch. See [punch detection](https://github.com/sahilshahpatel/Pro-Bending/wiki/Punch-Detection) for more information on how punches are detected.

The flight path of fire has yet to be designed. TODO: Design flight path of fire and create equation.

Idea: Use a Bezier curve with R0 being the pulled back position of the punch, R1 being the release position of the punch, and R2 being the follow through position of the punch (changes over time for a set amount of time to allow for follow through).