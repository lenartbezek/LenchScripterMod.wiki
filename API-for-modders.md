If you want your mod activating blocks, but don't want to simulate key presses or write your own reflection code, you can use this API to do it through Lench Scripter Mod.

Your mod can interact with Lench Scripter Mod in three ways:
* **Full**  
If Lench Scripter Mod is installed and loaded, you can reference it's assembly and use all of it's functionality. This way you can extend what the user can do through Python scripts, use Block handlers or implement your own.
* **API-only**  
If Lench Scripter Mod is installed without IronPython binaries and loaded by the mod loader, it runs in API-only mode. It will still initialize Block handlers on simulation and you can still use them normally. Python engine will be unavailable.
This is how [Advanced Controls Mod](https://github.com/lench4991/AdvancedControlsMod) uses it.
* **Library**  
If Lench Scripter Mod is not installed and loaded, you can use it as a library, meaning you have to call methods like InitializeBlockHandlers and CallUpdate by yourself.

# Example use cases

* **Control blocks**  
    Use Block handler objects to control blocks. These are the same objects that get passed to the Python script.
    ```cs
    Piston p = BlockHandlers.GetBlock(myBlockBehaviour) as Piston;
    p.Extend();
    p.SetPosition(0.5f);

    Steering s = BlockHandlers.GetBlock(otherBlockBehav) as Steering;
    s.SetAngle(23);
    ```
* **Implement your own Block handlers**  
    Extend the functionality of the scripting mod by implementing your own Block handlers.
    ```cs
    // Extend Block class to create a custom Block handler.
    class MyBlock : Block
    {
        MyBlock(BlockBehaviour bb) : base(bb)
        {
            // initialisation code
        }

        void DoStuff()
        {
            Debug.Log("my block did stuff");
        }
    }
    
    // Add it as a Block handler for a new Block type,
    // or replace an existing one before simulation starts.
    BlockHandlers.AddBlockHandler(123, typeof(MyBlock));
    // Mod will now create MyBlock object for every block of type 123.

    // Use it during simulation.
    MyBlock b = BlockHandlers.GetBlock(someBlockBehav) as MyBlock;
    b.DoStuff();
    ```
    See [Block handlers source code](https://github.com/lench4991/LenchScripterMod/tree/master/LenchScripterMod/Blocks) for more information on the base class.

* **Access Mod's script scope**  
    You can access the mod's Python environment to access the users' script scope.
    ```cs
    // Environment used by the scripting mod.
    var python = PythonEnvironment.ScripterEnvironment;
    
    var value = python.GetVariable<float>("some_variable");

    object eval_result;
    bool success = python.Execute("1 + 2", out eval_result);
    if (!success)
    {
        Debug.Log("Error:");
        Debug.Log(PythonEnvironment.FormatException(python.LastException));
    }
    ```
* **Create your own Python environment**  
    You can create your own and separate environment for running your Python code.
    ```cs
    var python = PythonEnvironment();

    python.SetVariable("x", 3);

    // Instead of calling Execute, you can compile any Python code to a Func<object>.
    // Use this if you're executing the same code many times.
    var myfunc = python.Compile("1 + 2 + x");
    var result = myfunc.Invoke();
    ```

# Documentation
## BlockHandlers

Contains all Block handler related functionality. Use this to manipulate blocks or implement your own Block handlers.

| Members                                                | Description                                                                                                                                                                                  |
|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AddBlockHandler (_int_ BlockType, _Type_ BlockHandler) | Add custom BlockHandler to be initialized for blocks of BlockType. Must derive from Block base class. Custom Block handlers need to be set before they are initialized.                      |
| InitializeBlockHandlers()                              | Initializes Block handler objects for every block in the machine. Is called automatically at the start of the simulation if scripting mod is loaded, otherwise you need to call it yourself. |
| DestroyBlockHandlers()                                 | Clears the dictionary with references to the Block handlers. Is called automatically at the end of the simulation if scripting mod is loaded, otherwise you need to call it yourself.        |
| GetBlock (_BlockBehaviour_ bb)                         | Returns Block handler for a given BlockBehaviour object.                                                                                                                                     |
| GetBlock (_Guid_ guid)                                 | Returns Block handler for a block with given Guid.                                                                                                                                           |
| GetBlock (_String_ id)                                 | Returns Block handler for a block with given sequential identifier.                                                                                                                          |
| GetBlocks()                                            | Returns a List of all initialized Block handlers.                                                                                                                                            |
| GetID (_GenericBlock_ block)                           | Returns sequential identifier of a block during building.                                                                                                                                    |
| CallFixedUpdate()                                      | Calls FixedUpdate method of all initialised Block handlers. Is called automatically if the scripting mod is loaded, otherwise you need to call it yourself.                                  |
| CallLateUpdate()                                       | Calls LateUpdate method of all initialised Block handlers. Is called automatically if the scripting mod is loaded, otherwise you need to call it yourself.                                   |
| CallUpdate()                                           | Calls Update method of all initialised Block handlers. Is called automatically if the scripting mod is loaded, otherwise you need to call it yourself.                                       |

## PythonEnvironment

Represents a Python script scope with imported CLR modules. All scripting mod interaction with Python is done through this module.

| Members                                           | Description                                                                                                                                                                      |
|---------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Enabled                                           | Is script enabled to be ran on simulation start.                                                                                                                                 |
| Loaded                                            | Are Python assemblies loaded and engine ready to be initialised.                                                                                                                 |
| LastException                                     | Last exception that occured during Python code execution.                                                                                                                        |
| ScripterEnvironment                               | Main PythonEnvironment instance used by the scripting mod.                                                                                                                       |
| CallUpdate()                                      | CallsPython Update function. Returns true and does nothing if currently loaded script has no Update function. Returns false on error, saves exception and stops execution.       |
| CallFixedUpdate()                                 | Calls Python FixedUpdate function. Returns true and does nothing if currently loaded script has no Update function. Returns false on error, saves exception and stops execution. |
| Compile(_String_ code)                            | Compiles code into a function, that is run in current scope.                                                                                                                     |
| Execute(_String_ expression)                      | Executes Python expression. Returns true if successful.                                                                                                                          |
| Execute(_String_ expression, _out object_ result) | Executes Python expression and saves result in out parameter. Returs true if successful.                                                                                         |
| LoadCode(_String_ code)                           | Compiles and executes code from string. Checks for Update and FixedUpdate functions. Returns true if successful.                                                                 |
| LoadScript(_String_ path)                         | Compiles and executes code from file. Checks for Update and FixedUpdate functions. Returns true if successful.                                                                   |
| ContainsVariable(_String_ name)                   | Returns true if the current scope contains variable with given name.                                                                                                             |
| GetVariable(_String_ name)                        | Returns value of the variable with given name in the current scope.                                                                                                              |
| GetVariable\<T\>(_String_ name)                     | Returns value of the variable with given name in the current scope as type T.                                                                                                    |
| _static_ InitializeEngine()                       | Initializes IronPython engine. Is called by constructor if not currently initialised.                                                                                            |
| _static_ DestroyEngine()                          | Destroys IronPython engine.                                                                                                                                                      |
| _static_ FormatException(_Exception_ e)           | Formats given exception to Python style.                                                                                                                                         |