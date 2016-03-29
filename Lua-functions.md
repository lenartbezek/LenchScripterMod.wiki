To manipulate Besiege blocks, use methods in an object named `besiege`:

### log(string msg)
Used to print into console.

`besiege:log("Hello World")`

### getTime()
Used to get time in milliseconds from the start of the simulation.

`ms = besiege:getTime()`

### setToggleMode(string blockId, string toggleName, bool value)
Used to toggle various block properties.

`besiege:setToggleMode("FLYING SPIRAL 3", "REVERSE", true)`

More information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### setSliderValue(string blockId, string sliderName, float value)
Used to set slider value of various block properties.
Can be set over the limits of maximum and minimum slider values.

`besiege:setSliderValue("FLYING SPIRAL 3", "FLYING SPEED", 3.4)`

More information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### getToggleMode(string blockId, string toggleName)
Used to get the toggle value of various block properties.
Throws an exception if the property is not found.

`is_automatic = besiege:setToggleMode("FLYING SPIRAL 3", "AUTOMATIC")`

More information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### getSliderValue(string blockId, string sliderName)

Used to get the slider value of various block properties.
Throws an exception if the property is not found.

`range = besiege:getSliderValue("FLAMETHROWER 2", "RANGE")`

More information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### getPosition(string blockId)
Return the coordinates of the block in a form of UnityEngine.Vector3. Default argument is starting block.

`rocket_pos_vector3 = besiege:getPosition("ROCKET 3")`   
`rocket_pos_x = rocket_pos_vector3.x`

### getVelocity(string blockId)
Returns the velocity vector of the blocks rigidbody in a form of UnityEngine.Vector3. Default argument is starting block.

`wheel_velocity = besiege:getVelocity("WHEEL 4")`   
`wheel_vertical_velocity = wheel_velocity.y`

### getEulerAngles(string blockId)
Returns the euler angles vector of the specified block, respective to the blocks forward, right, up vectors. If no argument is used, starting block is used. Values are returned in a form of UnityEngine.Vector3 in range from 0 to 360 degrees.

`rotation = besiege:getEulerAngles('PROPELLER 4')`

Following angle functions are swapped in a way to fit starting blocks initial position. This means that at the start of the simulation, starting blocks angles will be 0, 0, 0.

**getHeading(string blockId)**

Returns the directed heading angle in degrees, ranging from 0 to 360.

**getPitch(string blockId)**

Returns the directed pitch angle in degrees, ranging from -180 to 180.

**getRoll(string blockId)**

Returns the directed roll angle in degrees, ranging from -180 to 180.

**getYaw(string blockId)**

Returns the directed yaw angle in degrees, ranging from -180 to 180.

### getAngularVelocity(string blockId
Returns the angular velocity vector of the blocks rigidbody in a form of UnityEngine.Vector3. Default argument is starting block.

`wheel_angular = besiege.getAngular("WHEEL 7")`

### getRaycastHit()

Returns the point where mouse cursor is pointing in a form of UnityEngine.Vector3.