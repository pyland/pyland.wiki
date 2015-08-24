The following tutorial is a walk-through of the process to create a simple challenge.
You will need to have intermediate python knowledge to follow this tutorial.

## Creating a challenge map
To create challenges you will need to have installed the Tiled editor: http://www.mapeditor.org/ or `sudo apt-get install tiled`.

Once you've installed Tiled, open up the editor and then work through the tutorials on the Tiled website: https://github.com/bjorn/tiled/wiki. 

After you understand how to use Tiled, you'll be able to start building challenges.
## Using Tiled to build a challenge map
There are three main types of layers that we will be dealing with, they are
* Visual Layers
* Special Layers
* Object Layers

### Visual Layers

The visual layers are made only for aesthetic purposes. For example, in the picture below, the layer named ground is a visual layer and serves to display the grassy ground.


![visual0](http://i.imgur.com/tr6KDcH.png)

Water is also a visual layer, and it displays the water above the grass. The picture below shows just the water layer

![visual1](http://i.imgur.com/ZQpxEsl.png)

Our last couple of visual layers for this level are the layers for trees and the bridges/rocks. The order in which they appear correspond to the ordering in the tile list. Concretely, since the tree layer is above the water layer, all sprites in the tree layer will be rendered above all the sprites in the water layer, and since the water layer is above the ground layer, all of the water sprites will be rendered above the ground sprites.

![visual2](http://imgur.com/P57vNWm.png)

### Special Layers
Special layers are ways to indicate to the engine the property of a specific tile. The special layer sprites can be found in the special layers tab of the tile-sets. Currently the special layers are standard (nothing), immovable (red tile), water (blue), and quicksand (yellow). The red-tiles indicate that objects cannot move there (e.g. a wall or a rock) and the blue tiles indicate that that tile is water (different objects may behave differently in water than on a standard tile)

The picture below shows just the special layer tile and the picture following it shows the special layer on top of the visual layers. We've made it so that all of the red sprites are over the trees/rocks and the water special tile over the lake.

![](http://i.imgur.com/4TiVaGe.png)
![](http://i.imgur.com/P0DutOg.png)

NOTE: IT IS VERY IMPORTANT THAT THE NAME OF THE SPECIALLAYER IS "SpecialLayer"

###Object Layer

Finally we have the juicy bit, the Object Layer. Everything in this layer contains our objects, or anything that might require scripts. For example, it would contain the main player, any npcs, any enemies, any triggers/trap doors that our player might interact with.

The images below show the object layer, and the final tileset design with all the layers shown

![Imgur](http://i.imgur.com/OZTf0LU.png)
![Imgur](http://i.imgur.com/2D3GnX0.png)

We place the sprites by selecting any sprite in the tile set and placing it in the object layer. It is very important that when you place the object, you snap the sprite to the tile grid. This can by done by holding control whilst placing the object.

The tile sprite that you place into the grid is irrelevant, as the sprite that the engine loads corresponds to the name of the object we've just inserted. For example in the picture below, we are naming the crocodile objects characters/enemies/crocodiles/croc_0. This is telling the engine to load from the character/enemies/crocodiles path in the game-objects folder and call the object croc_0. The format of a object name is ~path to file/object_name. It is very important that the ~path_to_file name is correct, or else the level will not be able to load
 
![Imgur](http://i.imgur.com/qEiWhOy.png)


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
