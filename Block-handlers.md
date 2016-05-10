Instead of specifying block's identifier on each function call, you can **use blocks like objects** and call their fields and methods. This approach allows for more block-specific functionality.

```lua
rocket = besiege:getBlock("ROCKET 1") -- get block reference

rocket:Launch() -- call methods
rocket:action("LAUNCH") -- standard actions
rocket:setSliderValue("THRUST", 3) -- set properties
has_fired = rocket:hasFired() -- additional block-specific functionality
```

# Base Block Handler
Every block will have the following fields and methods. These methods have the same signatures as the static functions from `besiege` wrapper documented on [Lua functions](https://github.com/lench4991/LenchScripterMod/wiki/Lua-functions) page, except for their first block identifier argument, which is now the block handler instance.

* **_string_ BlockName**  
This field contains the block name. Can be modified and is used for debugging purposes.

* **_int_ BlockType**  
This field contains the block type ID.

* **_bool_ exists()**  
Used to check if the block is present in a physical form. Returns false on destroyed or intangible blocks.

        bomb = besiege:getBlock("BOMB 1")
        if not bomb:exists() then
            besiege:log("Bomb has exploded.")

* **_void_ action(_string_ actionName)**  
Makes a block do the specified action for the duration of the frame. If you call it on every frame, the block will do the action continuously. For full list of actions, see the [property identifirers page](https://github.com/lench4991/LenchScripterMod/wiki/Property-identifiers).

        cannon:action("SHOOT")

## Property methods
Following functions access blocks properties using additional property identifiers. You can get more information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers). If the property is not found, they throw a `PropertyNotFoundException`.

* **_void_ setToggleMode(_string_ toggleName, _bool_ value)**  
Used to toggle various block properties.

        wheel:setToggleMode("AUTOMATIC", true)

* **_void_ setSliderValue(_string_ sliderName, _float_ value)**  
Used to set slider value of various block properties.
Can be set over the limits of maximum and minimum slider values.

        flying_spiral:setSliderValue("FLYING SPEED", 3.4)

* **_bool_ getToggleMode(_string_ toggleName)**  
Used to get the toggle value of various block properties.

        is_automatic = wheel:getToggleMode("AUTOMATIC")

* **_float_ getSliderValue(_string_ sliderName)**  
Used to get the slider value of various block properties.

        range = flamethrower:getSliderValue("RANGE")

Functions `getSliderMin(...)` and `getSliderMax(...)` return the slider's editor minimum and maximum values, but since you can assign any value with setSliderValue function, they are pratcically useless.

## Key methods
Functions used to manipulate block's key bindings do so with action identifiers. These are case insensitive and equal to the display name in the in-game key mapper window. For example, a wheel will have key bindings for `FORWARDS` and `REVERSE`.

* **_void_ addKey(_string_ keyName, _int_ keyValue)**  
Used to add key binding to the block's action, specified by key name.

        wheel:addKey("FORWARDS", KeyCode.F)

* **_void_ replaceKey(_string_ keyName, _int_ keyValue)**  
Used to replace the first key binding of the blocks action, specified by key name.

        wheel:replaceKey("FORWARDS", KeyCode.G)

* **_int_ getKey(_string_ keyName)**  
Returns the first key binding integer value of the blocks action, specified by key name.

        key = rocket:getKey("LAUNCH")
        besiege:log("Launched by pressing a key with code:" .. key))

* **_void_ clearKeys(string blockId, string keyName)**  
Clears all key bindings for the specified action.

        rocket:clearKeys("LAUNCH")

## Block's transformation methods
* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getPosition()**  
Return the coordinates of the block in a vector.

        rocket_pos_vector3 = rocket:getPosition()   
        rocket_pos_x = rocket_pos_vector3.x

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getEulerAngles()**  
Returns the Euler angles vector of the specified block, respective to the blocks forward, right, up vectors. Values are returned in ranges 0-360 or 0-2*PI.

        rotation = my_block:getEulerAngles()

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getForward()**  
Returns the forward direction vector of the block.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getUp()**  
Returns the up direction vector of the block.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getRight()**  
Returns the right direction vector of the block.

## Block's rigid body methods
Following functions require the block to have physics properties and thus cannot be called on blocks like Camera or Pin block, or on blocks that have been destroyed. If a block does not have a rigid body, `NoRigidBodyException` is thrown.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getVelocity()**  
Returns the velocity vector of the block's rigid body in units per second.

        wheel_velocity = wheel:getVelocity()  
        wheel_vertical_velocity = wheel_velocity.y

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getAngularVelocity()**  
Returns the angular velocity vector of the block's rigid body in units per second.

        wheel_angular = wheel:getAngularVelocity()

* **_float_ getMass()**  
Returns the mass of the block.

        ballast_mass = my_ballast:getMass()

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ getCenterOfMass()**  
Returns the center of mass, relative to the block's position as a vector.

        cannon_com = cannon:getMass()
        -- to transform it into world center of mass:
        cannon_world_com = cannon_com + besiege:getPosition("CANNON 1")

# Derived Block Handlers
Following classes extend the base block handler's functionality with additional methods.

### Cannon
(Cannon, Shrapnel Cannon)

* **_void_ Shoot()**  

### Cog
(Wheel, Large wheel, Powered Cog)

* **_void_ SetInput(_float_ value=1)**  
Sets input value of the cog for the duration of the frame, making it rotate. Default value 1 makes it rotate forwards with normal speed.

### Decoupler

* **_void_ Explode()**  
Explodes the joint.

### Flamethrower

* **_void_ Ignite()**  
Ignites the flamethrower.

* **_void_ setRemainingTime(_float_ t)**  
Sets the remaining burning time of the flamethrower in seconds.

* **_float_ getRemainingTime()**  
Returns the remaining burning time of the flamethrower in seconds.

### Flying Spiral

* **_void_ Spin()**  

### Grabber

* **_void_ Detach()**  

### Grenade

* **_void_ Detonate()**  

### Piston

* **_void_ Extend()**  
* **_void_ SetPosition(_float_ t)**  
Moves the piston to the position between fully compressed and extended positions. 0 for fully compressed and 1 for fully extended, or vice-versa if the piston is flipped (extended by default).

### Rocket

* **_void_ Launch()**  
* **_bool_ hasFired()**  

### Spring
(Spring, Rope and Winch)

* **_void_ SetInput(_float_ rate)**  
The rate at which to contract the spring or rope.
Unwinds if the rate is negative.
* **_void_ Contract()**  
* **_void_ Wind()**  
* **_void_ Unwind()**  

### Steering
(Steering Hinge, Steering)

* **_void_ SetInput(_float_ value=1)**  
Sets input value of the steering for the duration of the frame, making it rotate. Default value 1 makes it rotate left with normal speed.

* **_void_ SetAngle(_float_ angle)**  
Makes the joint move to the desired angle.
Calling SetInput() or action() will interrupt this movement.

* **_float_ GetAngle()**  
Returns the angle of the joint.

### Water Cannon

* **_void_ Shoot()**  

### [Automatron (by spaar)](http://forum.spiderlinggames.co.uk/forum/main-forum/besiege-early-access/modding/41665)

* **_void_ Activate()**  
Triggers Automatron's actions.