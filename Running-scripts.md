The Mod looks for scripts to load in the /Besiege_Data/Scripts subfolder of your game's directory. Scripts are bound to their machines by sharing the same filename (with a different extension), so name your script file like this: \<machine name>.lua. The game decides which script to load by looking at the last saved/loaded machine's name, so make sure to save your machine first if you're building from scratch.

The scripts starts executing at the start of simulation and ends at the end of it.

`onUpdate()` is called on every frame.

`onFixedUpdate()` is called on every frame at a fixed rate.

`onKeyDown(key)` is called once for every key press.

`onKeyUp(key)` is called once when a key is released

`onKeyHeld(key)` is called every frame a key is held.

Example script:

```lua

wheel_id = "WHEEL 1"
direction = 1
speed = 0

besiege:setToggleMode(wheel_id, "AUTOMATIC", true)

function onUpdate()
    -- updates the speed on every frame
    besiege:setSliderValue(wheel_id, "SPEED", speed * direction)
    -- reset values
	speed = 0
end

function onKeyDown(key)
    -- inverts the direction of the spinning when I is pressed
    if key == KeyCode.I then
        direction = direction * -1
		besiege:log(string.format("New direction: %d", direction))
    end
end

function onKeyHeld(key)
    -- the wheel spins when U is held down
    if key == KeyCode.U then
        speed = 1
    end
end
```

Script options can be accessed through the Lua Script Options window (default Ctrl+U).

![Lua Script Options](http://puu.sh/oS2L4/d577538b96.jpg)