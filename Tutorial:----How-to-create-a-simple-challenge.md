The following simple tutorial is a walk through of the process to create a simple challenge

## Creating a challenge map
To create challenges you will need to have installed the Tiled editor: http://www.mapeditor.org/ or `sudo apt-get install tiled`.

Once you've installed Tiled, open up the editor and then work through the tutorials on the Tiled website: https://github.com/bjorn/tiled/wiki. 

After you understand how to use Tiled, you'll be able to start building challenges.
## Using Tiled to build a challenge map
You need to create the following Tile layers, in this order and using these exact names - keep the capitalisation:
* Ground
* Overlay
* Collisions
* Objects

Then create the following Object layers, again, in this order:
* Objects
* Interactions

### Layer description
* Ground: Put the ground tiles on this layer e.g. the grass
* Overlay: Put tiles which have transparent regions on this layer e.g. trees.
* Collisions: Mark collisions on this layer. You can use any tile that you want as the engine uses the fact that a tile is at this point on the layer to make a tile collidable.
* Objects: This layer is for tiles which you will never need to move or interact with. It is used for tiles that you wish to change on the map e.g. animating some grass.
* Objects: Put any characters on this layer. . This will be the image of the characer and then give it a name such as sprite/1 or crocodile/1. The names are in a class/name format.
* Interactions: This layer is for objects that you will interact with e.g. fruit or crates. You place the object on this layer. Use Ctrl to lock the objects to a grid position when you place the object.

Use these layers as the base to interact with the engine. You can add additional layers if you want to to build up more detailed terrain.

Once you've finished building your map, save it into the maps directory with the same file name as your challenge, adding the .tmx file extension. This will allow it to be loaded by the engine.

## Writing the challenge code
Challenges are written in C++ code. From the project's root directory, navigate to src/challenges. In challenges, copy the base_challenge.cpp and base_challenge.hpp files and rename them to use names for the new challenges you want to introduce - I'll use NAME as the placehold in this tutorial. 

You need to then add this challenge to the Makefile. Go to project's root directorn then into src/. Open up Makefile.files and, under the CHALLENGE_OBJS target, add the name of the challenge to the list. If this is not the last element in the list, make sure you add a space and then a backslash after the name, like so:

```
CHALLENGE_OBJS = \
...
challenges/NAME.o \
...
```

Now, go into the .cpp and .hpp files you copied. Change the name's of the classes to the NAME you selected for the challenge. Remember to update the header guards!

You're now ready to start writing a challenge. Take a look at some of the challenges that have already been written in the challenges directory to get an idea of how you can use the different systems in the engine to build challenges.

The functions you need to put code in:
* The construcutor:  You should place initialization code here. 
* start: This function is called when the engine runs the challenge, you  can place additional initialization code here. Alternatively, if you want lazy initialization of the challenge, put your initilization code into start rather than the constructor.
* finish: This function should be called when you want to finish the challenge. You need to update this function to use the challenge id that you assign to this challenge. This id uniquely identifies the challenge and is used to save progress.
* The destructor: Perform any clean-up that you need to in this function.

To add your challenge to the game. Open up main.cpp and then find the pick_challenge function. 
You need to add another case statement to this method. The following in the base code which you should customize to your challenge.
```
case YOUR_CHALLENGE_ID:
map_name ="../maps/" + YOUR_MAP_NAME;
challenge_data->map_name = map_name;
challenge = new YOURCHALLENGECLASSNAME(challenge_data);
break;
```

Once this code has been added, you can run your challenge. Do this by setting the next_challege field to your challenge's id. This needs to be the ChallengeData class that is created in the main function, before the game loop begins rendering. ALternatively, open up the StartScreen challenge and add another interaction square to warp you to your challenge when the player steps onto it.





## Making sprites (player controllable characters)
You need to use the make_sprite function in ChallengeHelper. Read the documentation in ChallengeHelper for a description of all of the parameters. 
```
//creating monkey helper
int monkey_id = ChallengeHelper::make_sprite(
this,
"sprite/monkey",
"Milo",
Walkability::BLOCKED,
"south/still/1"
);
```
## Making interactable elements
Interactable elements are objects which have been added to the Interactions layer. They are not rendered to the map. If you want something to be visible at this point, add the tile onto one of the tile layers in Tiled e.g. Overlay. 
When a map object moves onto this position then this interaciton wil be called.

Here is some example code:
```
// checking if all fruits are in crate
ChallengeHelper::make_interaction("dropoff/", [] (int id_of_object_to_trigger) {
    //Put code to handle the event.


    return true;
});
```

##Printing output
To print output to the notification box, use the following:
```
Engine::print_dialogue("Villager",
                       "Hi there!"
);
```
The first parameter is the name that will be displayed next to the text (the second paramter).





