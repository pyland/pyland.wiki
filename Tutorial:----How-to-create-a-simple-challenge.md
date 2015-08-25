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
Challenges are written in python code. From the project's root director, navigate to /game/levels/ and duplicate the Template folder and rename it to the name of your level. Open the folder and locate the layout.tmx file. This is the tiled map file of your level discussed above. Next open the scripts folder and locate the start.py. This is the script you can edit to customize the level. 

Some things you may want to call at the beginning of the level include

player_one.focus() 

This is assuming that you've placed an object in the tiled file that is a player and called player_one. This path to the player folder is /characters/player/, thus the name it should be given in the tiled file should be /characters/player/player_one. 

In script.py we can override the methods of various objects to give them different behavior.
Below we've used the Template and created two objects, the player and a tile_trigger.

![Imgur](http://i.imgur.com/crocaxE.png)

Here is the current start.py file:

```python

player_one.focus()

```
![Imgur](http://i.imgur.com/r3GkhiV.gif)

The default action for stepping on the tile_trigger is to print "I've just been walked on by: ???" but if we override the player_walked_on(self, player) method (this method is run every time the tile_trigger is stepped on) of the tile trigger, we can change the event that occurs. 

The start.py file is now 

```python
player_one.focus()
hello_world.player_walked_on = lambda player_object: engine.show_dialogue("Hello World!")
```

Now whenever we walk onto the tile we will see "Hello World"

![Imgur](http://i.imgur.com/9o1BPZf.gifv)

And that's it. We hope that you enjoy making challenges for Pyland! 

The documentation on the objects and their methods will be linked here soon.
