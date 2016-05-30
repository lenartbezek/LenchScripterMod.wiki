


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