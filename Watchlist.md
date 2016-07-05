Watchlist is a better alternative to console debugging.  
By default, you can open it with `Ctrl + I`.

It can access global Python variables by name. Local variables can be reported through script.
```python
Besiege.Watch("Display name:", variable)
```

Global variables can be edited. If you wish to report a global variable through script and be able to edit it, you must report it with it's name as display name
```python
example_var = Vector3(1, 2, 3)
Besiege.Watch("example_var")
# or
Besiege.Watch("example_var", example_var)
```

![Watchlist](http://i.imgur.com/fNUljX5.jpg)

