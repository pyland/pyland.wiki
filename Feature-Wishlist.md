#### GUI
* [ ] Add smaller buttons - currently the graphics for the tiles are 64x64 tiles, thus limiting the smallest icon
* [ ] Adding buttons for all the keybinding e.g. opening the editor and zoom
* [ ] Add images of the sprites to the sprite selection buttons
* [ ] Add sprite status updates to the sprite selection buttons

#### Game Play
* [ ] Open world playground - saveable sandboxed area for users to build there own world, using rewards from previous challenges.
* [ ] Game Saving - allow users to save progress within a challenge, instead of just if a challenge has been completed and then be able to load there saved challenge
* [ ] Flexible level selection - currently must be completed in total order, though any previously completed level can we replayed, this could be improved to a partial ordering and saving if each level has been completed on a per level basis 
* [ ] User select gender of sprite & enter their name on start up for the main character
* [ ] Add game music and sounds
* [ ] Adding in game points/currency/treasure to reward user & motivate replaying levels

#### Text Editor
* [ ] Integrated text editor using Qt - similar to approach taken by [Sonic Pi](https://github.com/samaaron/sonic-pi/), this has been started in [test/integrated_editor](pyland/blob/master/test/integrated_editor);
* [ ] Currently the "E" keybinding opens the editor with the script of the in focus sprite, it would be nice if this open all sprite scripts.

#### Python API
* [ ] Change the core gameplay engine so that levels can be scripted in Python.
* [ ] Adding explanation text to Python error messages to help the user to decode them, e.g. this is FileNotFound so check that you have saved your script;
* [ ] A Python function library for the user to add to and use, allowing them to easily use code from previous challenges in later ones;
* [ ] Display code for actions as they are done manually by the user, maybe a RECORD feature
* [ ] Option to give multiple sprites the same script
* [ ] Add a `has(item)` API call

#### Network
* [ ] Multiplayer - allowing users sprites to occupy the same map at the same time
* [ ] Sharing progress - allowing users to easily share there score/screencast/screenshots online
* [ ] Github Code Sharing - similar to [tealight](https://github.com/tealight/tealight)

#### Distribution
* [ ] Windows Port
* [ ] Mac Port 

#### Challenge Ideas
* [ ] Simple Movement - walking between places to introduce loops. Begin by introducing walking using manual controls (arrow keys or WASD). Next, introduce the walk(direction) function and its use, have the user walk to a fixed destination close by. Next, ask the user to walk to a destination far away, introduce the for construct and guide the user to get to location. Get the user to reach a few more locations using this method, demonstrating how malleable and reuseable the code is.
* [ ] Cleaning the forest floor - using nested for loops to reach all the squares on on a forest floor. The user is presented with a sprite cleaning the forest by walking around randomly. This user is guided to find a more effective solution, which involves using a nest for loops to reach all squares in the forest floor.
* [ ] Bin packing - There are several crates of different sizes and the user has a set number of objects that they need to put in these crates.They don’t need to move their character, they tell an NPC where to put them and the NPC will tell them if a crate is full or not. They will need to implement variables to do this (maybe arrays if we want to introduce this concept for more advanced users)  to track the number of items they still need to place and how many they need to put in a crate. E.g. the crates have an id or loading bay number and they tell this to the NPC.
* [ ] Catch the monkey (MULTI-SPRITE) - extension of earlier walking exercise to catch a pet ghost using a user defined function. Begin by bring back the last walking exercise. Guide the user to abstract over the code to write there own function called walkto(x,y). The user then goes on to write a loop to get the location of the ghost, then walk to the ghost and repeat until the user successfully catches the ghost. Person in each room - ghost goes through walls - something different in each room
* [ ] Sorting - using the previous challenges working with walking and object interaction to get the user to sort some items into crates. There will likely be a shopkeeper whose stall has overturned or was looted, and they need help fixing up the mess. The crates will only take one type of item and there will be a pile of items from which the user takes the item to sort. They then have to decide which crate to put the item in, move their character to the crate and then place the item in the crate, before moving back to the pile. The character needs to do this until the pile is exhausted. 
* [ ] Builder sprite (EXTENSION) - introduce open world concepts of building
* [ ] Treasure Map - Follow treasure map that says e.g. “walk around tree 10 times” etc. When this completes a door opens/treasure appears. This demonstrates basic sequencing.
In order to gain access to a cave with treasure, you need to make a picture of a certain type in the sand (introducing turtle graphics). e.g. draw a triangle. Or rather than just mowing a lawn, why not make crop circles?
* [ ] Counting - A counting task to introduce variables. e.g. Collect fruit from the ground and report back how many were apples. Could introduce dictionaries in a similar way. e.g. count different precious items (rubies, diamonds, gold rings) and update a dictionary. Lots of if statements and variables would be infeasible. Your reward for completing it successfully is of course a small portion of that person’s treasure.
* [ ] Cipher challenge - need to decode a passphrase to open a door (e.g. caesar shift)
* [ ] Algorithms: tree traversal - You are exploring caves or a dense forest area. Each opening has one entrance and multiple exits ahead of you. You must find your way to the treasure (and keep track of your path?). A depth first search won’t work as some paths are infinite
* [ ] Following - A challenge could involve following someone else or a path set by them. For instance, they drop breadcrumbs (or your puncture a sack so they drop something else irregularly?). Your program must move in the squares, search each square to find the marker, and then follow these markers.
* [ ] Crocs & Boats - Two locals offer to help you cross a crocodile infested river. You are trying to cross in a boat, but the challenge has you controlling the two helpers. Crocodiles move towards the boat from either direction, and the helpers must periodically throw food in the river to distract the crocodiles and make them change direction.
* [ ] Simon Says - could introduce and motivate lists. For instance a door has a lock that requires you to repeat a complex tune back to it (or a sequence of tunes). The easy solution has you writing a program that appends the notes to a list, and then iterates over that list to play the correct notes back