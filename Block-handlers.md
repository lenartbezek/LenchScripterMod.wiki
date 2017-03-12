Instead of specifying block's identifier on each function call, you can **use blocks like objects** and call their fields and methods. This approach allows for more block-specific functionality.

```python
rocket = Besiege.GetBlock("ROCKET 1") # get block reference

rocket.Launch() # call methods
rocket.Action("LAUNCH") # standard actions
rocket.SetSliderValue("THRUST", 3) # set properties
has_fired = rocket.HasFired() # additional block-specific functionality
```

# Base Block Handler
Every block will have the following fields and methods.

* **_string_ BlockName**  
This field contains the block name. Can be modified and is used for debugging purposes.

* **_int_ BlockType**  
This field contains the block type ID.

* **_bool_ Exists**  
Used to check if the block is present in a physical form. Returns false on destroyed or intangible blocks.

    ```python
    bomb = Besiege.GetBlock("BOMB 1")
    if not bomb.Exists:
        print "Bomb has exploded."
    ```

* **_void_ Action(_string_ actionName)**  
Makes a block do the specified action for the duration of the frame. If you call it on every frame, the block will do the action continuously. For full list of actions, see the [property identifiers page](https://github.com/lench4991/LenchScripterMod/wiki/Property-identifiers).

    ```python
    cannon.Action("SHOOT")
    ```

## Property methods
Following functions access blocks properties using additional property identifiers. You can get more information on property identifiers [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Property-identifiers). If the property is not found, they throw a `PropertyNotFoundException`.

* **_void_ SetToggleMode(_string_ toggleName, _bool_ value)**  
Used to toggle various block properties.

    ```python
    wheel.SetToggleMode("AUTOMATIC", true)
    ```

* **_void_ SetSliderValue(_string_ sliderName, _float_ value)**  
Used to set slider value of various block properties.
Can be set over the limits of maximum and minimum slider values.

    ```python
    flying_spiral.SetSliderValue("FLYING SPEED", 3.4)
    ```

* **_bool_ GetToggleMode(_string_ toggleName)**  
Used to get the toggle value of various block properties.

    ```python
    is_automatic = wheel.GetToggleMode("AUTOMATIC")
    ```

* **_float_ GetSliderValue(_string_ sliderName)**  
Used to get the slider value of various block properties.

    ```python
    range = flamethrower.GetSliderValue("RANGE")
    ```

Functions `GetSliderMin(...)` and `GetSliderMax(...)` return the slider's editor minimum and maximum values.

## Key methods
Functions used to manipulate block's key bindings do so with action identifiers. These are case insensitive and equal to the display name in the in-game key mapper window. For example, a wheel will have key bindings for `FORWARDS` and `REVERSE`.

* **_void_ AddKey(_string_ keyName, _int_ keyValue)**  
Used to add key binding to the block's action, specified by key name.

    ```python
    wheel.AddKey("FORWARDS", KeyCode.F)
    ```

* **_void_ ReplaceKey(_string_ keyName, _int_ keyValue)**  
Used to replace the first key binding of the blocks action, specified by key name.

    ```python
    wheel.ReplaceKey("FORWARDS", KeyCode.G)
    ```

* **_int_ GetKey(_string_ keyName)**  
Returns the first key binding integer value of the blocks action, specified by key name.

    ```python
    key = rocket.GetKey("LAUNCH")
    print "Launched by pressing a key with code:" + str(key)
    ```

* **_void_ ClearKeys(string blockId, string keyName)**  
Clears all key bindings for the specified action.

    ```python
    rocket.ClearKeys("LAUNCH")
    ```

## Block's transformation methods
* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ Position**  
Return the coordinates of the block in a vector.

    ```python
    rocket_pos_vector3 = rocket.Position  
    rocket_pos_x = rocket_pos_vector3.x
    ```

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ Rotation**  
Returns the Euler angles vector of the block in degrees.

    ```python
    rotation = my_block.Rotation
    rotation_radians = my_block.RotationRad
    ```

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Quaternion.html)_ RotationQuaternion**  
Returns the blocks rotation as a quaternion.

    ```python
    rotation = my_block.Quaternion
    ```

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ Forward**  
Returns the forward direction vector of the block.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ Up**  
Returns the up direction vector of the block.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ Right**  
Returns the right direction vector of the block.

## Block's rigid body methods
Following functions require the block to have physics properties and thus cannot be called on blocks like Camera or Pin block, or on blocks that have been destroyed. If a block does not have a rigid body, `NoRigidBodyException` is thrown.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ Velocity**  
Returns the velocity vector of the block's rigid body in units per second.

    ```python
    wheel_velocity = wheel.Velocity 
    wheel_vertical_velocity = wheel_velocity.y
    ```

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ AngularVelocity**  
Returns the angular velocity vector of the block's rigid body in radians per second.

    ```python
    wheel_angular = wheel.AngularVelocity
    wheel_angular_degrees = wheel.AngularVelocityDeg
    ```

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ InertiaTensor**  
Returns the diagonal inertia tensor of mass relative to the center of mass.

    ```python
    wheel_it = wheel.InertiaTensor
    ```

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ InertiaTensorRotation**  
Returns the rotation of the inertia tensor as Euler angles in degrees.

    ```python
    it = wheel.InertiaTensorRotation
    it_radians = wheel.InertiaTensorRotationRad
    it_quaternion = wheel.InertiaTensorRotationQuaternion
    ```

* **_float_ Mass**  
Returns the mass of the block.

    ```python
    ballast_mass = my_ballast.Mass
    ```

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ CenterOfMass**  
Returns the center of mass, relative to the block's position as a vector.

    ```python
    cannon_com = cannon.CenterOfMass
    # to transform it into world center of mass:
    cannon_world_com = cannon_com + cannon.Position
    ```

# Derived Block Handlers
Following classes extend the base block handler's functionality with additional methods.

### Cannon
(Cannon, Shrapnel Cannon)

* **_void_ Shoot()**  
Shoots the cannon.

### Cog
(Wheel, Large wheel, Powered Cog)

* **_void_ SetInput(_float_ value=1)**  
Sets input value of the cog for the duration of the frame, making it rotate. Default value 1 makes it rotate forwards with normal speed.

### Crossbow

* **_void_ Shoot()**  
Shoots the crossbow.
* **_int_ Ammo**  
Amount of arrows remaining. Can be changed.

### Decoupler

* **_void_ Explode()**  
Explodes the joint.

### Flamethrower

* **_void_ Ignite()**  
Ignites the flamethrower.

* **_float_ RemainingTime**  
Remaining burning time of the flamethrower. Can be changed.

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
* **_bool_ HasFired()**  
* **_bool_ HasExploded()**  

### Spring
(Spring, Rope and Winch)

* **_void_ SetInput(_float_ rate)**  
Contracts the spring or rope at a given rate.
Unwinds if the rate is negative.
* **_void_ Contract(_float_ rate)**  
* **_void_ Wind(_float_ rate)**  
* **_void_ Unwind(_float_ rate)**  

### Steering
(Steering Hinge, Steering)

* **_void_ SetInput(_float_ value=1)**  
Sets input value of the steering for the duration of the frame, making it rotate. Default value 1 makes it rotate left with normal speed.

* **_void_ SetAngle(_float_ angle)**  
Makes the joint move to the desired angle.
Calling SetInput() or action() will interrupt this movement.

* **_float_ GetAngle()**  
Returns the angle of the joint.

### Vacuum Block

* **_void_ Toggle()**  
Activates or deactivates the vacuum block.
* **_bool_ Active**  
Is vacuum block currently active. Can be set.

### Water Cannon

* **_void_ Shoot()**  

### [Automatron (by spaar)](http://forum.spiderlinggames.co.uk/index.php?threads/automatron-1-1-2-besiege-v0-3-spaar-s-mod-loader-tgyd-s-block-loader-id-410.3004/)

* **_void_ Activate()**  
Triggers Automatron's actions.

### [Vector Thruster (by Pixali)](http://forum.spiderlinggames.co.uk/index.php?threads/vector-thrusters-v1-1-8-v0-3-id-790.3356/)

* **_bool_ IsOn**  
Is the thruster activated.

* **_bool_ CodeControlled**  
Is thruster to be controlled exclusively by code. When set to `True`, it will ignore key presses.

* **_float_ HorizontalBias**  
Horizontal bias of the thruster in range from -1 (left) to +1 (right). Zero for center.

* **_float_ VerticalBias**  
Vertical bias of the thruster in range from -1 (down) to +1 (up). Zero for center.

* **_float_ Power**  
Determines the width of the nozzle. Less for more power. In range from -1.25 to 1.25.