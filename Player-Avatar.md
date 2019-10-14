This page details the information that must be kept about the player avatar.

# Body Position and Inverse Kinematics
With basic VR gear, we will have access to the position of player's heads and hands. However, we will want a more accurate picture of the body position of the player. For that, we will use [inverse kinematics](https://en.wikipedia.org/wiki/Inverse_kinematics#Inverse_kinematics_and_3D_animation). Specifically, we will use the [VRArmIK](https://assetstore.unity.com/packages/tools/animation/vrarmik-120188) asset to get information on shoulder position. As mentioned in the [earthbending page](https://github.com/sahilshahpatel/Pro-Bending/wiki/Earthbending), having elbow positions would be ideal, but inverse kinematics is not reliable for elbow position.

# Bending States
To keep track of the many actions a player could be doing, each hand/controller will be assigned a `BendingState` enum with a value of `None` (default), `Controlling`, or `Punching`. For information on the transition to the controlling state, see the bending pages ([earth](https://github.com/sahilshahpatel/Pro-Bending/wiki/Earthbending), [fire](https://github.com/sahilshahpatel/Pro-Bending/wiki/Firebending], or [water](https://github.com/sahilshahpatel/Pro-Bending/wiki/Waterbending)). For information on the transition to the punching state, see (punch detection)[https://github.com/sahilshahpatel/Pro-Bending/wiki/Punch-Detection).

Because of the differences for each bending type, there will be separate prefabs for earthbending avatars, firebending avatars, and waterbending avatars.