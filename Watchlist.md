Watchlist is a better alternative to console debugging.  
By default, you can open it with `Ctrl + I`.

It can access global Lua variables by name. Local variables can be reported through script.
```python
Besiege.Watch("Display name:", variable)
```

Global variables can be edited. If you wish to report a global variable through script and be able to edit it, you must report it with it's name as display name
```python
global_variable = 123
Besiege.Watch("global_variable")
# or
Besiege.Watch("global_variable", global_variable)
```

![Watchlist](http://puu.sh/p4NeS/0dba9d2f41.jpg)

