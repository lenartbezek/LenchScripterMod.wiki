This documentation is meant for modders to integrate their mods with this scripting mod.

* If you need your mod activating blocks during simulation, but don't want to simulate key presses or implement your own reflection code, using these APIs is a good way to do it. Full documentation on Block handlers [here](https://github.com/lench4991/LenchScripterMod/wiki/Block-handlers).

        using LenchScripter;
        using LenchScripter.Blocks;
        
        Piston myPiston = BlockHandlers.GetBlock(myBlockBehaviour) as Piston;
        myPiston.Extend()
        myPiston.setSliderValue("SPEED", 2)

* If you want your custom block to have it's own Block handler with special functionality, you can derive one of the classes in LenchScripter.Blocks namespace. View base class source [here](https://github.com/lench4991/LenchScripterMod/blob/master/LenchScripterMod/Blocks/Block.cs). Automatron example [here](https://github.com/lench4991/LenchScripterMod/blob/master/LenchScripterMod/Blocks/Automatron.cs). Your class will be passed to Lua script through besiege:getBlock() function.

        public class MyBlockHandler : Block
        {
        // Override virtual methods
        }
        
        // Add or replace block handler type for your desired block type
        // Handlers are initialised at the start of the simulation
        AddBlockHandler(410, typeof(Automatron)) // adds Automatron handler
        AddBlockHandler(59, typeof(MyBlockHandler)) // replaces Rocket(59) handler

* If you need to interact with Lua environment, you can use methods from the LenchScripter.Lua class. Complete documentation below.

For these APIs to work, the mod needs to be loaded and enabled by the Mod Loader, although Lua can be disabled in the settings menu or through the API if you do not want it executing scripts.

# LenchScripter namespace

Contains Main APIs.

## BlockHandlers class

* **_Block_ GetBlock(_System.Guid_ BlockGUID)**  
Retrieve the Block handler for the block with with it's GUID. 

* **_Block_ GetBlock(_BlockBehaviour_ bb)**  
Retrieve the Block handler for the given BlockBehaviour script. 

* **_List\<Block\>_ GetBlocks()**  
Retrieve all initialized Block handlers. 

* **_void_ AddBlockHandler(_int_ BlockType, Type BlockHandler)**  
Add custom BlockHandler to be initialized for blocks of the specified BlockType (Block ID). Must derive from LenchScripter.Blocks.Block base class. 

* **_event_ OnInitialisation()**  
Is called when block handlers are initialised, that is on first frame of the start of the simulation. Use this event to make sure your mod uses block handlers after they have been created.

* **_bool_ Initialised**  
Returns whether block handlers are currently initialised. Will be true during simulation.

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