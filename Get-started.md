Hello and thank you for downloading my scripting mod!

With this guide, I will try to show you how to get started using my scripting mod to control your creations by taking you through the process of making a few machines, starting very simple and going more advanced every time.

### How it works

As you probably noticed if you downloaded the mod, it comes with an example machine and script. The script comes in a separate folder called Scripts and has the same name as the machine, but with .lua extension. 

This is how the mod finds the right script to run. It starts when you start the simulation.

### 1. Writing your first script

Let's make something simple. We want a vehicle that can run at different speeds. We will do this by setting it's wheels speed sliders in the script.

If you looked around in [Lua functions page](https://github.com/lench4991/LenchScripterMod/wiki/Lua-functions), you might have noticed the function called  
 `setSliderValue(string blockId, string sliderName, float value)`. This is what we will be calling.

***

The first argument to the function is `blockId`, or block identifier. It specifies which block we want to manipulate.  
To get the blocks identifier, you must open the console by pressing `Ctrl+K` by default.  
Then, point at the wheel and press `Left Shift`. You will see something like this:
![Block identifiers](http://puu.sh/o9N5p/759201600b.jpg)

`WHEEL 1 	 7b700250-b1fd-4aae-834e-c1db9f8b5d8e`

These are actually two block identifiers for the same block. You can use either of those. The first one (name + number) is the sequential identifier. It's the most simple way to select your block, but you must be careful because it's number might change if you place more wheels.

The second identifier is the block's GUID. This one will not change unless you delete the block. It can also be seen in the .bsg file. If you are modifying your machine a lot, you will probably want to use this one.

Let's say we decide to use GUIDs. At the beginning of the script we can save them in a variable to avoid typing them again.

```lua
left_wheel = "eddb3c49-94b2-4cb7-b304-b7108e214694"
right_wheel = "7b700250-b1fd-4aae-834e-c1db9f8b5d8e"
```

***

The second argument specifies the slider we want to change. Some blocks have multiple sliders, so this is necessary. To select a slider, just look at it's name in the block's properties window:
![Block properties](http://puu.sh/o9PQm/c42e573880.jpg)

Now we can set the wheels to super fast, even beyond what you're allowed to in-game.
```lua
besiege:setSliderValue(left_wheel, "SPEED", 4)
besiege:setSliderValue(right_wheel, "SPEED", 4)
```

***

Try running the script. It's not what we want yet. We want the speed to change at the press of a key.

For this, we need to write a function:
```lua
function onKeyDown(key)
    -- handle key press
end
```

This function will be called every time you press a key. If you want something to happen at a keypress, you will put the code in here.

Let's create a variable called `v` for speed. Every time we press I, we will increase it, and every time we press K, we will decrease it. Then we update the slider value.

```lua
v = 1

function onKeyDown(key)
    if key == KeyCode.I then
        v = v + 0.2
    end
    if key == KeyCode.K then
        v = v - 0.2
    end
    besiege:setSliderValue(left_wheel, "SPEED", v)
    besiege:setSliderValue(right_wheel, "SPEED", v)
end
```

There we go. We can now change the speed of the car while driving it!  
Want to see how the speed changes? Press `Ctrl+I` to open the Lua Watclist, type `v` into the field and press add.
You can now see the variable value and even change it by clicking on it.

