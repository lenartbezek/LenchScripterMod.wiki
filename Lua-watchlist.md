Lua watchlist is a better alternative to console debugging.  
By default, you can open it with `Ctrl + I`.

It can access global Lua variables by name. Local variables can be reported through script.
```lua
besiege:watch("Display name:", variable)
```

Global variables can be edited. If you wish to report a global variable through script and be able to edit it, you must report it with it's name as display name
```lua
global_variable = 123
besiege:watch("global_variable")
-- or
besiege:watch("global_variable", global_variable)
```

![Lua watchlist](http://puu.sh/o6RzS/5c1cb8fe7a.jpg)

