# Overview
The core of the Python scripting system to support scripts for objects can be found in the src/python_embed directory.
Files:
* api.hpp: The objects to be wrapped for the Python API. 
* api.cpp: The implementations of the Python API calls to use the Engine API. The purpose of these functions is to essentially wrap the API calls in the engine.hpp C++ file.
* scripts/bootstrapper.py: This file contains the python functions which can be called by the Python scripts. 
* engine.hpp and engine.cpp: The Engine API calls which the python C++-side scripts will be using.

##Steps to add an API call:
1. Add to scripts/bootstrapper.py (in the create_execution_scope function) the python API function you wish to add. Take a look at the other functions in this folder to see how this should be done.
2. In the return statement for the create_execution_scope function, add the name of the function that you are adding along with a string which will be the name that the python scripts will use to call it.
3. Add to the Entity class in api.hpp and api.cpp the C++ function that you wish to call from the python function you're adding. 
4. Add to engine.hpp and engine.cpp the new function which you are going to call from Python. This funciton should make edits to the game state using the event system so that these updates are thread-safe 