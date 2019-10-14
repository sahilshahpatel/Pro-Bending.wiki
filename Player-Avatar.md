This page details the information that must be kept about the player avatar.

# Body Position and Inverse Kinematics
TODO: explain IK

# Bending States
To keep track of the many actions a player could be doing, each hand/controller will be assigned a `BendingState` enum with a value of `None` (default), `Controlling`, or `Punching`. For information on the transition to the controlling state, see the bending pages ([earth](https://github.com/sahilshahpatel/Pro-Bending/wiki/Earthbending), [fire](https://github.com/sahilshahpatel/Pro-Bending/wiki/Firebending], or [water](https://github.com/sahilshahpatel/Pro-Bending/wiki/Waterbending)). For information on the transition to the punching state, see (punch detection)[https://github.com/sahilshahpatel/Pro-Bending/wiki/Punch-Detection).