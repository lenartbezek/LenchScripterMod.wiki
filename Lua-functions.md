### Contents
* [Miscellaneous functions](#miscellaneous-functions)  
* [Lua watchlist](#lua-watchlist)  
* [Activating blocks](#activating-blocks)  
* [Property functions](#property-functions)  
* [Key functions](#key-functions)  
* [Vector functions](#vector-functions)  
  * [Miscellaneous](#miscelaneous)  
  * [Block's transformation](#blocks-transformation)  
  * [Block's rigid body](#blocks-rigid-body)
* [Marks](#marks)
* [Modded blocks](#modded-blocks)


To manipulate Besiege blocks, use methods in an object named `besiege`.

## Miscellaneous functions<a name="miscellaneous"></a>

* **_void_ log(_string_ msg)**  
Used to print into console.

        besiege:log("Hello World")

* **_float_ getTime()**  
Used to get time in seconds from the start of the simulation, independent of the in-game timescale slider.
This time runs independent of Unity engine, so it's useful for measuring if your script takes too long to execute.

        s = besiege:getTime()

* **_float_ getScaledTime()**  
Used to get time in milliseconds from the start of the simulation, consistent with the in-game timescale slider. Use this for calculating velocity and rate of change.

* **_bool_ exists(_string_ blockId)**  
Used to check if the block is present in a physical form. Returns false on destroyed or intangible blocks.

        if !besiege:exists("BOMB 1") then
            besiege:log("Bomb has exploded.")

* **_Block_ getBlock(_string_ blockId)**  
Returns the block handler for the block. With it, you can use blocks like an instance of a class.
Read more [on the Block handlers page](https://github.com/lench4991/LenchScripterMod/wiki/Block-handlers).

## Lua watchlist

Instead of logging your debugging information to console, you can use the [Lua watchlist](https://github.com/lench4991/BesiegeScripterMod/wiki/Lua-watchlist).

* **_void_ watch(_string_ name, _System.Object_ value)**  
Reports the value to the watchlist under the specified display name.

        besiege:watch("Rocket velocity:", besiege:getVelocity("ROCKET 1"))

* **_void_ clearWatchlist()**  
Clears all entries from watchlist.

## Activating blocks
Blocks are activated by specifying their action, which is identical to the display name of the key bind, for example `IGNITE` for flamethrowers or `FORWARDS` for wheels. For full list of actions, see the [property identifirers page](https://github.com/lench4991/LenchScripterMod/wiki/Property-identifiers).

* **_void_ action(_string blockId_, _string_ actionName)**  
Makes a block do the specified action for the duration of the frame. If you call it on every frame, the block will do the action continuously.

        besiege:action("CANNON 1", "SHOOT")

## Property functions<a name="property"></a>
Following functions access blocks properties using additional property identifiers. If the property is not found, a `PropertyNotFoundException` is thrown. You can get more information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers).

* **_void_ setToggleMode(_string_ blockId, _string_ toggleName, _bool_ value)**  
Used to toggle various block properties.

        besiege:setToggleMode("FLYING SPIRAL 3", "REVERSE", true)

* **_void_ setSliderValue(_string_ blockId, _string_ sliderName, _float_ value)**  
Used to set slider value of various block properties.
Can be set over the limits of maximum and minimum slider values.

        besiege:setSliderValue("FLYING SPIRAL 3", "FLYING SPEED", 3.4)

* **_bool_ getToggleMode(_string_ blockId, _string_ toggleName)**  
Used to get the toggle value of various block properties.

        is_automatic = besiege:setToggleMode("FLYING SPIRAL 3", "AUTOMATIC")

* **_float_ getSliderValue(_string_ blockId, _string_ sliderName)**  
Used to get the slider value of various block properties.

        range = besiege:getSliderValue("FLAMETHROWER 2", "RANGE")

Functions `getSliderMin(...)` and `getSliderMax(...)` return the slider's editor minimum and maximum values, but since you can assign any value with setSliderValue function, they are pratcically useless.

## Key functions
Functions used to manipulate blocks key bindings do so with action identifiers. These are case insensitive and equal to the display name in the in-game key mapper window. For example, a wheel will have key bindings for `FORWARDS` and `REVERSE`.

* **_void_ addKey(_string_ blockId, _string_ keyName, _int_ keyValue)**  
Used to add key binding to the block's action, specified by key name.

        besiege:addKey("WHEEL 1", "FORWARDS", KeyCode.F)

* **_void_ replaceKey(_string_ blockId, _string_ keyName, _int_ keyValue)**  
Used to replace the first key binding of the blocks action, specified by key name.

        besiege:replaceKey("WHEEL 1", "FORWARDS", KeyCode.F)

* **_int_ getKey(_string_ blockId, _string_ keyName)**  
Returns the first key binding integer value of the blocks action, specified by key name.

        key = besiege:getKey("ROCKET 1", "LAUNCH")
        besiege:log("Rocket is launched by pressing:" .. key))

* **_void_ clearKeys(_string_ blockId, _string_ keyName)**  
Clears all key bindings for the specified action.

        besiege:clearKeys("ROCKET 1", "LAUNCH")

## Vector functions
Following functions that return a vector do so using [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html).  
You can call any of its C# fields and methods through NLua reflection.

Examples:
```lua
v = Vector3(1, 3, 5.3)
besiege:log(v:ToString())
v = v + Vector3(1, 0, 0)
v = v * 3
x_component = v.x
m = v.magnitude
angle = Vector3:Angle(a, b)
```

* **useDegrees()** and **useRadians()**  
Used to toggle between using degrees or radians. Degrees are used by default.  
After a call, all functions returning angles will return them in the specified units.

        besiege:useRadians()
        radian_vector = besiege:getEulerAngles("SPINNING 1")

### Block's transformation

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getPosition(_string_ blockId)**  
Return the coordinates of the block in a vector. Default argument is starting block.

        rocket_pos_vector3 = besiege:getPosition("ROCKET 3")   
        rocket_pos_x = rocket_pos_vector3.x

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getEulerAngles(_string_ blockId)**  
Returns the euler angles vector of the specified block. If no argument is used, starting block is used. Values are returned in ranges 0-360 or 0-2*PI.

        rotation = besiege:getEulerAngles('PROPELLER 4')

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getForward(_string_ blockId)**  
Returns the forward direction vector of the block. Default argument is starting block.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getUp(_string_ blockId)**  
Returns the up direction vector of the block. Default argument is starting block.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getRight(_string_ blockId)**  
Returns the right direction vector of the block. Default argument is starting block.

### Block's rigid body<a name="vetctor_rigidbody"></a>
Following functions require the block to have physics properties and thus cannot be called on blocks like Camera or Pin block.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getVelocity(_string_ blockId)**  
Returns the velocity vector of the block's rigidbody in units per second. Default argument is starting block.

        wheel_velocity = besiege:getVelocity("WHEEL 4")  
        wheel_vertical_velocity = wheel_velocity.y

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getAngularVelocity(_string_ blockId)**  
Returns the angular velocity vector of the block's rigidbody in units per second. Default argument is starting block.

        wheel_angular = besiege:getAngularVelocity("WHEEL 7")

* **_float_ getMass(_string_ blockId)**  
Returns the mass of the block.

        ballast_mass = besiege:getMass("BALLAST 1")

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getCenterOfMass(_string_ blockId)**  
Returns the center of mass, relative to the block's position as a vector.

        cannon_com = besiege:getMass("CANNON 1")
        -- to transform it into world center of mass:
        cannon_world_com = cannon_com + besiege:getPosition("CANNON 1")

* **_float_ getMachineMass()**  
Returns the mass of the machine.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getMachineCenterOfMass()**  
Returns the world center of mass of the machine as a vector.

## Raycasting
You can raycast (get the location where your mouse is pointing) using the following functions.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getRaycastHit()**  
Returns the point where mouse cursor is pointing in a form of a vector.

* **_TrackedCollider_ getRaycastCollider()**  
Returns a TrackedCollider object, containing information about the hit collider. Useful for tracking moving objects. You can get it's position with it's hit offset by calling getPosition() method. If the collider was destroyed and no longer exists, getPosition() will return it's last known position. You can check if the collider still exists by calling exists() method.

        tc = besiege:getRaycastCollider()
        pos = tc:getPosition()
        still_exists = tc:exists()

## Marks
With the following functions, you can easily put a mark (small coloured sphere object) to a desired location, to help you visualise and debug your scripts.

* **_Mark_ createMark(_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ pos)**  
Initializes and returns a Mark game object at the given position.

        mousepointer_location = besiege:getRaycastHit()
        mark = createMark(mousepointer_location)

* **_void_ clearMarks()**  
Clears all initialized marks.

Marks can be manipulated by calling methods from their class.

* **move(Vector3 target)**
* **setColor(Color c)**
* **clear()**

Example:
```lua
m = createMark(Vector3(1, 1, 1))
m:move(Vector3(2, 2, 2))
m:setColor(Color(0, 1, 0)) --green
m:clear()
```

## Modded blocks<a name="modded"></a>

If you use a modded block with TGYD's BlockLoader, you can access it's public methods through his BlockScript object.

        my_mod_blockscript:MyPublicMethod()

* **_BlockScript_ getBlockScript(_string_ blockId)**  
Returns the modded block's BlockScript object. If the block is not modded, throws an exception.

        drum = besiege:getBlockScript("WAR DRUM 1")
        time = 0
        
        function onUpdate()
            --- strike drum every second
            time = time + Time.deltaTime
            if time > 1 then
                drum:StrikeDrum()
                time = time - 1
            end
        end