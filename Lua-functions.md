To manipulate Besiege blocks, use methods in an object named `besiege`:

## Miscelaneous functions

### log(string msg)
Used to print into console.

`besiege:log("Hello World")`

### getTime()
Used to get time in milliseconds from the start of the simulation, independent of the in-game timescale slider.

`ms = besiege:getTime()`

### getScaledTime()
Used to get time in milliseconds from the start of the simulation, consistent with the in-game timescale slider.

## Property functions

Following functions access blocks properties using additional property identifiers. You can get more information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

### setToggleMode(string blockId, string toggleName, bool value)
Used to toggle various block properties.

`besiege:setToggleMode("FLYING SPIRAL 3", "REVERSE", true)`

### setSliderValue(string blockId, string sliderName, float value)
Used to set slider value of various block properties.
Can be set over the limits of maximum and minimum slider values.

`besiege:setSliderValue("FLYING SPIRAL 3", "FLYING SPEED", 3.4)`

### getToggleMode(string blockId, string toggleName)
Used to get the toggle value of various block properties.
Throws an exception if the property is not found.

`is_automatic = besiege:setToggleMode("FLYING SPIRAL 3", "AUTOMATIC")`

### getSliderValue(string blockId, string sliderName)

Used to get the slider value of various block properties.
Throws an exception if the property is not found.

`range = besiege:getSliderValue("FLAMETHROWER 2", "RANGE")`

Functions **getSliderMin(...)** and **getSliderMax(...)** return the sliders editor minimum and maximum values, but since you can assign any value with setSliderValue function, they are pratcically useless.

## Key functions

Functions used to manipulate blocks key bindings do so with action identifiers. These are case insensitive and equal to the display name in the in-game key mapper window. For example, a wheel will have key bindings for 'FORWARDS' and 'REVERSE'.

### addKey(string blockId, string keyName, int keyValue)

Used to add key binding to the blocks action, specified by key name.

`besiege:addKey("WHEEL 1", "FORWARDS", KeyCode.F)`

### replaceKey(string blockId, string keyName, int keyValue)

Used to replace the first key binding of the blocks action, specified by key name.

`besiege:replaceKey("WHEEL 1", "FORWARDS", KeyCode.F)`

### getKey(string blockId, string keyName)

Returns the first key binding integer value of the blocks action, specified by key name.

```lua
key = besiege:getKey("ROCKET 1", "LAUNCH")
besiege:log(string.format("Rocket is launched by pressing: %d", key))
```

### clearKeys(string blockId, string keyName)

Clears all key bindings for the specified action.
`besiege:clearKeys("ROCKET 1", "LAUNCH")`

## Vector functions

Following functions that return a vector do so using [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html). You can call any of its C# fields and methods through NLua reflection.

Examples:
```lua
v = Vector3(1, 3, 5.3)
besiege:log(v:ToString())
x_component = v.x
m = v.magnitude
angle = Vector3:Angle(a, b)
```

### getPosition(string blockId)
Return the coordinates of the block in a vector. Default argument is starting block.

`rocket_pos_vector3 = besiege:getPosition("ROCKET 3")`   
`rocket_pos_x = rocket_pos_vector3.x`

### getVelocity(string blockId)
Returns the velocity vector of the blocks rigidbody in units per second. Default argument is starting block.

`wheel_velocity = besiege:getVelocity("WHEEL 4")`   
`wheel_vertical_velocity = wheel_velocity.y`

### getEulerAngles(string blockId)
Returns the euler angles vector of the specified block, respective to the blocks forward, right, up vectors. If no argument is used, starting block is used. Values are returned in range from 0 to 360 degrees.

`rotation = besiege:getEulerAngles('PROPELLER 4')`

### getAngularVelocity(string blockId)
Returns the angular velocity vector of the blocks rigidbody in degrees per second. Default argument is starting block.

`wheel_angular = besiege.getAngular("WHEEL 7")`

### useDegrees() and useRadians()
Used to toggle between using degrees or radians. Degrees are used by default.
```lua
besiege:useRadians()
radian_vector = besiege:getEulerAngles("SPINNING 1")
```

### getRaycastHit()

Returns the point where mouse cursor is pointing in a form of a vector.

Following angle functions are swapped in a way to fit starting blocks initial position. This means that at the start of the simulation, starting blocks angles will be 0, 0, 0.

**getHeading(string blockId)**

Returns the directed heading angle in degrees, ranging from 0 to 360.

**getPitch(string blockId)**

Returns the directed pitch angle in degrees, ranging from -180 to 180.

**getRoll(string blockId)**

Returns the directed roll angle in degrees, ranging from -180 to 180.

**getYaw(string blockId)**

Returns the directed yaw angle in degrees, ranging from -180 to 180.

## Marks

With the following functions, user can easily put a mark (small coloured sphere object) to a desired location.

### createMark(Vector3 pos)

Initializes and returns a Mark game object at the given position.

```lua
mousepointer_location = besiege:getRaycastHit()
mark = createMark(mousepointer_location)
```

### clearMarks()

Clears all initialized marks.

Marks can be manipulated by calling methods from their class.

* move(Vector3 target)
* setColor(Color c)
* clear()

Example:
```lua
m = createMark(Vector3(1, 1, 1))
m:move(2, 2, 2)
m:setColor(Color(0, 1, 0)) --green
m:clear()
```

## Lua watchlist

Instead of logging your debugging information to console, you can use the [Lua watchlist](https://github.com/lench4991/BesiegeScripterMod/wiki/Lua-watchlist).

### watch(string name, System.Object value)
Reports the value to the watchlist under the specified display name.

`besiege:watch("Rocket velocity:", besiege:getVelocity("ROCKET 1"))`

### clearWatchlist()
Clears all entries from watchlist.

## Advanced use

### getBlock(string blockId)
Returns a [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) representing the BlockBehaviour component of the selected block.