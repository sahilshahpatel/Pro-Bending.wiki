This page explains the mechanics that govern Earthbending in the game.

# Game Constraints
Earthbenders can only bend/manipulate Earth Disk objects in the game. These Earth Disks are located in silos along the border of zones. See the [stadium page](https://github.com/sahilshahpatel/Pro-Bending/wiki/Stadium) for more information.

# Rules of Manipulation
Earthbenders can manipulate one Earth Disk per hand. Each Earth Disk is controlled based on the player's hand position, shoulder position, and hand rotation. (As a note, it would be much more optimal to use elbow position over shoulder position. However, elbow position is very hard to obtain accurately without an elbow tracker, which most players do not have.)

To begin bending a disk with a certain hand, an Earthbender must point to the disk and press the grip button. From here on out, pointing to an Earth Disk means that the ray from the player's shoulder to hand would intersect with the Earth Disk.

## Rotation
Once attached, the disk's rotation is set based on the player's hand rotation so that if the player's palm is facing down and is parallel to the plane of the ground, the disk is right-side-up and also parallel to the plane of the ground.

## Position
The disk's position is manipulated proportionally to the distance from the player's shoulder to their hand according to the formula: 
![equation](http://latex.codecogs.com/svg.latex?k%2A%5Cfrac%7BR_%7Bs%2Ch%7D%7D%7BR_%7B0s%2Ch%7D%7D) where ![k](http://latex.codecogs.com/svg.latex?k) is a tuneable proportionality constant, ![R_s,h](http://latex.codecogs.com/svg.latex?R_%7Bs%2Ch%7D) is the current vector from shoulder to hand and ![R_0s,h](http://latex.codecogs.com/svg.latex?R_%7B0s%2Ch%7D) is the original vector from shoulder to hand (saved when the player first begins bending a disk).

This ensures that the disk is always co-linear with the player's shoulder and hand, and that it's distance from the player's hand depends on how far the player's arm is extended.

# Rules of Attacking
As with all bending types, Earthbenders can launch their attack with a punch. See [punch detection](https://github.com/sahilshahpatel/Pro-Bending/wiki/Punch-Detection) for more information on how punches are detected.

When a punch transitions from maximum velocity to follow-through, the disk is released. It's tilt is determined by the tilt of the player's hand (as described above). It's velocity is determined by the velocity of the punch (a consequence of the position rules above). To direct the motion of the disk after release, we will use the model of a Frisbee:

![Frisbee force diagram](http://www.sciencebuddies.org/Files/2265/5/Aero_img016.gif)

The drag and gravity forces are predetermined by the physics engine of Unity. This leaves us with lift magnitude, lift direction, and initial velocity as our levers of control. Lift direction will be determined by the tilt of the disk, and we have already mentioned how the initial velocity will be set. So, ultimately, our only modifiable variable is the lift magnitude. It will likely be best to set this to a constant, all though it could be a function of some property of the punch itself.

# Bending States
To keep track of these different interactions, Earth Disks will have a `DiskState` enum attached to them with a value of either `None` (default), `Controlled`, or `Flying`.