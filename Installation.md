Mod can be installed for API only use or full use.

### Full installation
Required file structure
```
Mods
│   SpaarModLoader.dll
│   LenchScripterMod.dll
│   
└───Resources
    └───LenchScripter
        └───lib
                IronPython.dll
                IronPython.Modules.dll
                Microsoft.Dynamic.dll
                Microsoft.Scripting.Core.dll
                Microsoft.Scripting.dll
```

### API-only installation
LenchScripterMod.dll needs to be in Mods folder and loaded by the mod loader. This way, it will continue to initialize Block handlers for use by other mods.

### Use as a dependency
When the mod is not loaded by the mod loader, Block handlers need to be initialized manually through the API at the start of the simulation.