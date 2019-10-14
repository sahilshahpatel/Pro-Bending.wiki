This page explains the mechanics that govern Earthbending in the game.

# Game Constraints
Earthbenders can only bend/manipulate Earth Disk objects in the game. These Earth Disks are located in silos along the border of zones. See the [Stadium page](https://github.com/sahilshahpatel/Pro-Bending/wiki/Stadium) for more information.

# Rules of Manipulation
_These rules are not set in stone. However, they do reflect the current working idea for the game._

Earthbenders can manipulate one Earth Disk per hand. Each Earth Disk is controlled based on the player's hand position, shoulder position, and hand rotation. (As a note, it would be much more optimal to use elbow position over shoulder position. However, elbow position is very hard to obtain accurately without an elbow tracker, which most players do not have.)

To begin bending a disk with a certain hand, an Earthbender must point to the disk and press the grip button. From here on out, pointing to an Earth Disk means that the ray from the player's shoulder to hand would intersect with the Earth Disk.

## Rotation
Once attached, the disk's rotation is set based on the player's hand rotation so that if the player's palm is facing down and is parallel to the plane of the ground, the disk is right-side-up and also parallel to the plane of the ground.

## Position
The disk's position radius is manipulated proportionally to the distance from the player's shoulder to their hand according to the formula: 
![equation](http://latex.codecogs.com/svg.latex?k%2A%5Cfrac%7BR_%7Bs%2Ch%7D%7D%7BR_%7B0s%2Ch%7D%7D) where ![k](http://latex.codecogs.com/svg.latex?k) is a tuneable proportionality constant, ![R_s,h](http://latex.codecogs.com/svg.latex?R_%7Ds%2Ch%7D) is the current distance from shoulder to hand and ![R_0s,h](http://latex.codecogs.com/svg.latex?R_%7D0s%2Ch%7D) is the original distance from shoulder to hand (saved when the player first begins bending a disk).

TODO: Finish this
