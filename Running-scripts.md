The Mod looks for scripts to load in the /Besiege_Data/Scripts subfolder of your game's directory. Scripts are bound to their machines by sharing the same filename (with a different extension), so name your script file like this: \<machine name>.lua. The game decides which script to load by looking at the last saved/loaded machine's name, so make sure to save your machine first if you're building from scratch.

The scripts starts executing at the start of simulation and ends at the end of it.

`besiege:onUpdate()` is called on every frame.

`besiege:onKeyDown(key)` is called once for every keypress.

`besiege:onKeyHeld(key)` is called every frame a key is held.

Example script:

```lua

wheel_id = "WHEEL 1"
direction = 1
speed = 0

function besiege:onUpdate()
	-- updates the speed on every frame
	besiege.setSliderValue(wheel_id, "speed", speed * direction)
end

function besiege:onKeyDown(key)
	-- inverts the direction of the spinning when I is pressed
	key == besiege.keyCodes.I then
		direction = direction * -1
	end
end

function besiege:onKeyHeld(key)
	-- the wheel spins when U is held down
	key == besiege.keyCodes.U then
		speed = 1
	else
		speed = 0
	end
end
```