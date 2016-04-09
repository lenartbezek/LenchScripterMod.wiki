The following is a list of functions used in Rbtwrrr's and Lachcim's mods with short guides on how to port them.

As you probably noticed, Lench Scripter Mod functions are called like methods of an object, rather than elements of a table. This means you will be typing `besiege:function()` with a colon rather than `besiege.function()` with a dot.

For all Lench Scripter Mod functions look [here](https://github.com/lench4991/BesiegeScripterMod/wiki/Lua-functions).

**besiege.log(string message)**  
Ports to `besiege:log(string message)`.

### Property functions

For functions dealing with toggle and slider properties, you will need to pass a property identifier in addition to the blocks identifier and value.

**besiege.hasSlider(number id)**  
Does not exist in this mod.

**besiege.getSliderValue(number id)**  
`besiege:getSliderValue(string blockId, string sliderName)`

**besiege.setSliderValue(number id, number value)**  
`besiege:setSliderValue(string blockId, string sliderName, number value)`

**besiege.getSliderMinValue(number id)**  
`besiege:getSliderMin(string blockId, string sliderName)`

**besiege.getSliderMaxValue(number id)**  
`besiege:getSliderMax(string blockId, string sliderName)`

**besiege.canToggle(number id)**  
Does not exist in this mod.

**besiege.setToggleMode(number id, boolean mode)**  
`besiege:setToggleMode(string blockId, string toggleName, boolean value)`

### Angle and position functions

**besiege.getPositionX(number id)**  
```lua
vector = besiege:getPosition(string blockId)
vector.x
```

**besiege.getPositionY(number id)**  
```lua
vector = besiege:getPosition(string blockId)
vector.y
```

**besiege.getPositionZ(number id)**  
```lua
vector = besiege:getPosition(string blockId)
vector.z
```
Angles are no longer measured between two blocks positions, but rather from the block's own transformation. To get an angle between two blocks, you will need to get blocks individual angles and then calculate the difference.

Note that this mod has two ways of getting angles from a block, one with getEulerAngles() that returns a vector, and one with individual functions like getYaw(). They do not return the same! Functions like getYaw() were intended for use on a starting block as a general rotation of your machine. If you build your machine facing the level, they will return proper values and you won't have to rotate them.

**besiege.getYaw(number id1, number id2)**  
**besiege.getPitch(number id2, number id2)**  
**besiege.getRoll(number id2, number id2)**  
``besiege:getEulerAngles(string blockId)``
or  
``besiege:getYaw(string blockId)"``
or  
``besiege:getPitch(string blockId)"``
or  
``besiege:getRoll(string blockId)"``
or  
``besiege:getHeading(string blockId)"``

### Overridable functions

**besiege.onUpdate()**  
This function is no longer part of the table. Change it to
```lua
function onUpdate()
    -- code executed on every frame
end
```

**besiege.onKeyHeld(number keyCode)**  
This function is no longer part of the table. Change it to
```lua
function onKeyHeld(key)
    -- code executed on every frame a key is pressed
end
```

**besiege.onKeyDown(number keyCode)**  
This function is no longer part of the table. Change it to
```lua
function onKeyDown(key)
    -- code executed once when a key is pressed
end
```

**besiege.onKeyUp(number keyCode)**  
Does not exist in this mod.

**besiege.keyCodes**  
The table containing key codes is renamed to resemble UnityEngine.KeyCode.  
Access them like so:
```lua
KeyCode.T
KeyCode.UpArrow
KeyCode.LeftShift
```