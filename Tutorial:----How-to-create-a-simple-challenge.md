The following tutorial is a walk-through of the process to create a simple challenge.
You will need to have intermediate C++ knowledge to follow this tutorial and basic experience with Makefiles is useful.

## Creating a challenge map
To create challenges you will need to have installed the Tiled editor: http://www.mapeditor.org/ or `sudo apt-get install tiled`.

Once you've installed Tiled, open up the editor and then work through the tutorials on the Tiled website: https://github.com/bjorn/tiled/wiki. 

After you understand how to use Tiled, you'll be able to start building challenges.
## Using Tiled to build a challenge map
You need to create the following Tile layers, in this order and using these exact names - keep the capitalisation:
* Ground
* Transision
* Scenery
* Scenery2
* Collisions
* Objects

Then create the following Object layers, again, in this order:
* Objects
* Interactions

### Layer description
* Ground: Put the ground tiles on this layer e.g. the grass
* Transition: Put tiles which represent a transition from one tile-type to another using transparencies. eg. From Beach to Grass
* Scenery: Put scenery in this layer. Such as trees.
* Scenery2: Put scenery which must be above other types of scenery in this layer
* Collisions: Mark collisions on this layer. We suggest using the cross tile in the test tileset for this.
* Objects (TMX Tile layer) This layer is for tiles which you will never need to move or interact with. It is used for tiles that you wish to change on the map e.g. animating some grass.
* Objects (TMX Object layer): Put any characters and objects on this layer. This will be the image of the character and then give it a name such as sprite/1, fruit/1 or crocodile/1. The names are in a class/name format. This will identify the position where you want to create the character in the C++ code of the challenge. **IMPORTANT** Use Ctrl to lock the objects to a grid position when you place the object.
* Interactions: This layer is for creating interaction points. Objects placed onto this layer are not rendered on the map. Instead, when you create an interaction point in C++, this object serves to provide a way to name a location on the map.  **IMPORTANT** Use Ctrl to lock the objects to a grid position when you place the object.

Use these layers as the base to interact with the engine. You can add additional layers if you want to build up more detailed terrain.

Once you've finished building your map, save it into the maps directory with the same file name as your challenge, adding the .tmx file extension. This will allow it to be loaded by the engine.

# Setting up challenge code
Challenges are written in C++ code. From the project's root directory, navigate to src/challenges. In challenges, copy the base_challenge.cpp and base_challenge.hpp files and rename them to use names for the new challenges you want to introduce - I'll use NAME as the placeholder in this tutorial. 

You need to then add this challenge to the Makefile. Go to project's root directory then into src/. Open up Makefile.files and, under the CHALLENGE_OBJS target, add the name of the challenge to the list. If this is not the last element in the list, make sure you add a space and then a backslash after the name, like so:

```
CHALLENGE_OBJS = \
...
challenges/NAME.o \
...
```

Now, go into the .cpp and .hpp files you copied. Change the names of the classes to the NAME you selected for the challenge. Remember to update the header guards!

You're now ready to start writing a challenge. Take a look at some of the challenges that have already been written in the challenges directory to get an idea of how you can use the different systems in the engine to build challenges.

The functions you need to put code in:
* The constructor:  You should place initialization code here. 
* start: This function is called when the engine runs the challenge, you  can place additional initialization code here. Alternatively, if you want lazy initialization of the challenge, put your initialization code into start rather than the constructor.
* finish: This function should be called when you want to finish the challenge. You need to update this function to use the challenge id that you assign to this challenge. This id uniquely identifies the challenge and is used to save progress.
* The destructor: Perform any clean-up that you need to in this function.

To add your challenge to the game. Open up main.cpp and then find the pick_challenge function. 
You need to add another case statement to this method. The following in the base code which you should customize to your challenge.
```C++
case YOUR_CHALLENGE_ID:
//The map name is the name of the tmx map file (include the file extension)
map_name ="../maps/" + YOUR_MAP_NAME;
challenge_data->map_name = map_name;
//Create an instance of your challenge class
challenge = new YOURCHALLENGECLASSNAME(challenge_data);
break;
```

Once this code has been added, you can run your challenge. Do this by setting the next_challenge field to your challenge's id. This needs to be the ChallengeData class that is created in the main function, before the game loop begins rendering. Alternatively, open up the StartScreen challenge and add another interaction square to warp you to your challenge when the player steps onto it.

# Writing challenges
Challenges are written using API calls available in Engine and in ChallengeHelper, as well as other objects in the engine. 

## Making sprites (player controllable characters)
You need to use the make_sprite function in ChallengeHelper. Read the documentation in ChallengeHelper for a description of all of the parameters. 
```C++
//creating monkey helper
int monkey_id = ChallengeHelper::make_sprite(
this,
"sprite/monkey",
"Milo",
Walkability::BLOCKED,
"south/still/1"
);
```
## Making interaction elements
Interaction elements are objects which have been added to the Interactions layer. They are not rendered to the map. If you want something to be visible at this point, add the tile onto one of the tile layers in Tiled e.g. Overlay. 
When a map object moves onto this position then this interaction will be called. As such, they are used to trigger events such as adding items to a crate when the player moves next to it or showing some text when the user stands next to a sign.

Here is some example code:
```C++
// checking if all fruits are in crate
ChallengeHelper::make_interaction("dropoff/", [] (int id_of_object_to_trigger) {
    //Put code to handle the event.


    return true;
});
```
###Making Objects
Objects are added to the Objects layer in the map (using Tiled). These objects are not rendered instead, these objects define named positions on the map which you can then use to make objects.  The make_objects function in ChallengeHelper is used to create objects from these named positions. This feature allows you to specify spawn points for objects the user can interact with such as crocodiles. These objects can have their own scripts that can be executed, as explained in the next section.
 
Here is some example code showing you how to create an object:
```C++
int croc_id = ChallengeHelper::make_object(
this,
"sprite/crocodile/1",
Walkability::BLOCKED,
"north/still/1"
);
```


### Adding NPCs' AI
To create the AI for NPCs, you can add a script to them. This will function in exactly the same way as the sprites however, the player cannot control the NPC or view their script in-game. Use this after a call to make_object.

```C++
//Get the object's properties, replace this with the name of your character
auto properties(map->locations.at("Objects/"+ YOUR_CHARACTER_NAME)); //Objects refers to the layer here
//Specify the object's script, this file path is relative to src/python_embed/scripts.
auto *a_thing(new Entity(properties.location, "" + OBJECT_SCRIPT_FILE_NAME, OBJECT_ID));
//Add the object to the interpreter so that it's script will be executed
croc->daemon = std::make_unique<LockableEntityThread>(challenge_data->interpreter->register_entity(*a_thing));
//Start the script
croc->daemon->value->halt_soft(EntityThread::Signal::RESTART);
```

##Printing output
To print output to the notification box, use the following:
```C++
Engine::print_dialogue("Villager",
                       "Hi there!"
);
```
The first parameter is the name that will be displayed next to the text (the second parameter).

### Picking up objects
To allow NPCs and characters to pick up objects, you need to make the object pickupable. See the documentation in ChallengeHelper for more information. The following code demonstrates making an object pickupable:
```C++
//Get the location of the object using the name you gave it on the map.
glm::ivec2 object_location = ChallengeHelper::get_location_object(name);
//The location that the player steps onto the pick up the object
glm::ivec2 pickup_location = glm::ivec2(0,0);
//The location that the object is dropped onto
glm::ivec2 finish_location =glm::ivec2(1,0);
//The location that the player steps onto to drop the object off
glm::ivec2 object_location = glm::ivec2(2,0);
//Make this object pickupable
ChallengeHelper::create_pickupable(object_location, object_location, finish_location, dropoff_location , object_id, true);
```

# Next steps
That's all that you need to know to start working on a challenge. The basic process to initialize a challenge is as follows.
* Start by adding a sprite for the player to control using make_sprite in ChallengeHelper
* Iterate through your interaction objects and use make_interactable to create interaction points in the game such as the drop off point next to a crate
* Iterate through your objects and use these to add in other player controllable characters, NPCs and objects the player can interact with (e.g. pick up), such as oranges.


And that's it. We hope that you enjoy making challenges for Pyland!
