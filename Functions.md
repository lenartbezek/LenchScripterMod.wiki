To interact with the game, use methods in a module named `Besiege`.

## Miscellaneous functions<a name="miscellaneous"></a>

* **_void_ Log(_string_ msg)**  
Used to print into console.

    ```python
    Besiege.Log("Hello World")
    ```

    You can also use the `print` keyword.

    ```python
    print "Hello World"
    ```

* **_float_ GetTime()**  
Returns time from the start of the simulation. Consistent with the in-game timescale slider.

    ```python
    t = Besiege.GetTime()
    ```

* **_void_ UseRadians()**  
Toggles all functions to return and take angles as Radians.

* **_void_ UseDegrees()**  
Toggles all functions to return and take angles as Degrees, as they do by default.


## Blocks
* **_bool_ Exists(_string_ blockId)**  
Used to check if the block exists is present in a physical form. Returns `False` for nonexisting, destroyed or intangible blocks.

    ```python
    if not Besiege.Exists("BOMB 1"):
        print "Bomb has exploded."
    ```

* **_Block_ GetBlock(_string_ blockId)**  
Returns the block handler for the block. With it, you can manipulate Besiege blocks.
Read more [on the Block handlers page](https://github.com/lench4991/LenchScripterMod/wiki/Block-handlers).

## Watchlist

Instead of logging your debugging information to console, you can use the [Watchlist](https://github.com/lench4991/BesiegeScripterMod/wiki/Watchlist).

* **_void_ Watch(_string_ name)**  
Adds a global variable to the watchlist.

    ```python
    x = 3
    Besiege.Watch("x")
    ```

* **_void_ Watch(_string_ name, _object_ value)**  
Reports the value to the watchlist under the specified display name.

    ```python
    Besiege.Watch("Rocket velocity:", rocket.Velocity)
    ```

* **_void_ ClearWatchlist()**  
Clears all entries from watchlist.

## Machine info

* **_float_ MachineMass**  
Returns the mass of the machine.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ MachineCenterOfMass**  
Returns the world center of mass of the machine as a vector.

## Raycasting
You can raycast your mouse pointer or a custom ray using the following functions.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ GetRaycastHit()**  
Returns the point where mouse cursor is pointing in a form of a vector.

* **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ GetRaycastHit(_Vector3_ origin, _Vector3_ direction)**  
Returns the point where a ray, defined by origin and direction vectors is pointing in a form of a vector.

* **_TrackedCollider_ GetRaycastCollider()**  
Returns a TrackedCollider object, hit by the mouse pointer raycast.

* **_TrackedCollider_ GetRaycastCollider(_Vector3_ origin, _Vector3_ direction)**  
Returns a TrackedCollider object, containing information about the hit collider. Useful for tracking moving objects.

    ```python
    tc = Besiege.GetRaycastCollider()
    ```

    * **_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ TrackedCollider.Position**  
    Returns tracked collider's position. If it no longer exists, it returns it's last known position.

    * **_bool_ TrackedCollider.IsBlock**  
    Does the collider represent a block. If so, you can retrieve it's reference with `Block` property.

    * **_Block_ TrackedCollider.Block**  
    Block handler object, represented by this collider.

    * **_string_ TrackedCollider.Name**  
    Name of the game object for identifying what's been hit.

    Example using GetRaycastCollider() function to get laser hit location.
    If it hits a WaterCannon, it shoots it. [View it in action](https://gfycat.com/NegligibleEntireBarracuda)
    ```python
    laser = Besiege.GetBlock("LASER 1")
    def Update():
        origin = laser.Position + laser.Forward
        direction = laser.Forward
        try:
            collider = Besiege.GetRaycastCollider(origin, direction)
            if collider.Name == "WaterCannon":
                collider.Block.Shoot()
        except Exception as e:
            # If raycast doesn't hit anything, it throws an exception.
            print e
    ```

## Marks
With the following functions, you can easily put a mark (small coloured sphere object) to a desired location, to help you visualise and debug your scripts.

* **_Mark_ CreateMark(_[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)_ pos)**  
Initializes and returns a Mark game object at the given position.

    ```python
    mousepointer_location = Besiege.GetRaycastHit()
    mark = Besiege.CreateMark(mousepointer_location)
    ```

* **_void_ ClearMarks()**  
Clears all initialized marks.

Marks can be manipulated by calling methods from their class.

* **Move(Vector3 target)**
* **SetColor(Color c)**
* **Clear()**

Example:
```python
m = Besiege.CreateMark(Vector3(1, 1, 1))
m.Move(Vector3(2, 2, 2))
m.SetColor(Color(0, 1, 0)) #green
m.Clear()
```