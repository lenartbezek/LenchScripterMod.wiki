This documentation is meant for modders to integrate their mods with this scripting mod.
For these to work, the mod needs to be loaded and enabled by the Mod Loader, although Lua can be disabled in the settings menu or through the API if you do not want it executing scripts.

# LenchScripter namespace

Contains Main APIs.

## BlockHandlers class

* **_Block_ GetBlock(_string_ BlockID)**  
Retrieve the Block handler for the block with given identifier (GUID or sequential identifier). 

* **_Block_ GetBlock(_BlockBehaviour_ bb)**  
Retrieve the Block handler for the given BlockBehaviour script. 

* **_List<Block>_ GetBlocks()**  
Retrieve all initialized Block handlers. 

* **_void_ AddBlockHandler(_int_ BlockType, Type BlockHandler)**  
Add custom BlockHandler to be initialized for blocks of the specified BlockType (Block ID). Must derive from LenchScripter.Blocks.Block base class. 

## Lua class

* **_NLua.Lua_ State**  
Readonly property for Lua state. Is null if Lua environment is not initialised. 

* **_bool_ Enabled**  
Is Lua enabled to start on simulation. Changing this during simulation will destroy or create Lua environment.

* **_bool_ IsActive**  
Is Lua environment currently initialised.

* **_bool_ IsExecuting**  
Is Lua currently executing code. 

* **_System.Object[]_ Evaluate(_string_ LuaExpression)**  
Evaluate Lua expression. Results are returned in an object array.

* **_void_ LoadScript(_string_ path)**  
Queues the script to load at the start or at the next frame of the simulation. 
Calling this before start of simulation will change what script is loaded for the current machine.
Calling this during simulation will load an additional script.
Path can be absolute or relative from Scripts folder. Extension can be omitted.

# LenchScripter.Blocks namespace

Contains all Block handler classes. Derive these and add or replace them with _void_ AddBlockHandler(_int_ BlockType, Type BlockHandler) function to implement your own.