# Creating challenges
To create challenges yu will need to have installed the Tiled editor: http://www.mapeditor.org/ or `sudo apt-get install tiled`.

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

## Writing the challenge code
In the 
