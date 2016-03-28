### log(string msg)
Used to print into console.

`besiege.log("Hello World")`

### getTime()
Used to get time in milliseconds from the start of the simulation.

`ms = besiege.getTime()`

### setToggleMode(string blockId, string toggleName, bool value)
Used to toggle various block properties.

`besiege.setToggleMode("FLYING SPIRAL 3", "REVERSE", true)`

More information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### setSliderValue(string blockId, string toggleName, float value)
Used to set slider value of various block properties.
Can be set over the limits of maximum and minimum slider values.

`besiege.setSliderValue("FLYING SPIRAL 3", "FLYING SPEED", 3.4)`

More information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### getToggleMode(string blockId, string toggleName)
Used to get the toggle value of various block properties.
Throws an exception if the property is not found.

`is_automatic = besiege.setToggleMode("FLYING SPIRAL 3", "AUTOMATIC")`

More information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### getSliderValue(string blockId, string toggleName)

Used to get the slider value of various block properties.
Throws an exception if the property is not found.

`range = besiege.getSliderValue("FLAMETHROWER 2", "RANGE")`

More information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### Position functions
Return the coordinates of the block. Default argument is starting block.

`rocket_pos_vector3 = besiege.getPosition("ROCKET 3")`   
`rocket_x_pos = besiege.getPositionX("ROCKET 2")`

`starting_block_x_pos = besiege.getPositionX()`

### Velocity functions
Returns the velocity vector of the blocks rigidbody. Default argument is starting block.

`wheel_y_velocity = besiege.getVelocityY("WHEEL 4")`

### Angle functions

Angle functions are swapped in a way to fit starting blocks initial rotation, instead of forward/right/up vectors.
This means that at the start of the simulation, starting blocks angles will be 0, 0, 0.

**getHeading(string blockId)**

Returns the directed heading angle in degrees, ranging from 0 to 360.

**getPitch(string blockId)**

Returns the directed pitch angle in degrees, ranging from -180 to 180.

**getRoll(string blockId)**

Returns the directed roll angle in degrees, ranging from -180 to 180.

**getYaw(string blockId)**

Returns the directed yaw angle in degrees, ranging from -180 to 180.

### Angular velocity functions
Returns the angular velocity vector of the blocks rigidbody. Default argument is starting block.

`wheel_z_velocity = besiege.getAngularZ("WHEEL 7")`

### getRaycastHit()

Returns the point where mouse cursor is pointing in a form of a xyz vector.