# Purpose  of this docoument
This document serves to give a broad overview of the engine and its subsystems. Further, more detailed explanations can be found in the header and code files of the individual classes which implement these systems.


# Event System
## Overview
The event system is used to manage events which occur during the game. The Event System makes use of C++11 lambda functions which are added to a thread-safe queue. These events are added to the queue in a FIFO priority and this is based upon the time when the add_event call completes. The event queues have multiple writers but only one reader. The events are only executed by this one reader. It is a requirement that none of the other threads in the engine make ANY changes to the game state except via the Event System. If they do make such changes, they are not thread-safe and the state of the game will be undefined. Thus, make all changes to game state via events as these execute in the main thread and are processed at the start of the next frame. The implementation is thoroughly commented in [event_manager.hpp](https://github.com/pyland/pyland/blob/master/src/event_manager.hpp) and [event_manager.cpp](https://github.com/pyland/pyland/blob/master/src/event_manager.cpp). 

The event system uses two queues, one for the current frame and one for the next frame.

![The two event queues](https://github.com/pyland/pyland/blob/master/docs/images/event_queues.png)

The events are held in a FIFO queue. The event manager makes no distinction between timed events and normal events. Instead, the add_timed_event function creates a wrapping lambda function around the supplied event. This wrapper is responsible for calculating how long the event has left to run and handles adding it to the next frame (or not if the event wishes to prematurely terminate).

![An example event queue](https://github.com/pyland/pyland/blob/master/docs/images/event_queue.png)

Below is a diagram showing what happens when process_events is called:
![The event sequence](https://github.com/pyland/pyland/blob/master/docs/images/event_sequence.png)

**Important Note:** The event system has a flush function. This is used to empty both the current and next frame queues. If this is used to clear the event system after a challenge has completed, e.g. to load the next challenge, then all threads which are capable of adding to the event queue for the previous challenge need to be killed before calling flush. If this is not done, then a thread from the previous challenge could add an event, which may have references to destructed objects e.g. the map. This event will then be executed and will cause undefined behaviour.

### Normal events
Normal events are used to change the game state in a thread-safe manner. They will be executed on the current frame. To use normal events, get an instance of the EventManager and then call it's add_event function. This takes a lambda function which returns a void and takes a void.

Here is some example code:
```C++
EventManager::get_instance().add_event( [] () {
        //Write code to change the game state here e.g. react to an action.
        std::cout << "Event Called" << std::endl;
    }
);
```

### Timed events
Timed events are to be used to run animation events that run for, say, one second and, each frame update the characters. This is achieved by executing the event each frame and continuing to do this as long as it wishes to be in the queue or until it is completed.
To use timed events, get an instance of the EventManager and then call it's add_timed_event function. This take a GameTime duration, in seconds, and then a lambda. This lambda takes a float, which is the total completion status of the event and returns a bool. When its completion status reaches 1.0, the event has completed i.e, its duration has expired. The event is called every frame so that if it wishes to terminate early it can by setting its return value to false. If the event wishes to be called again next frame, and it has still not completed, it should return true. If it wishes to be removed from the queue before its duration has expired, then it should return false. 

Here is some example code:
```C++
// Wait one second before triggering another event.
EventManager::get_instance().add_timed_event(GameTime::duration(0.025), [this] (float completion) {
    //Called every frame
    //Write per-frame code here

    //If the event has completed
    if (completion == 1.0) {
        //Called when the event's duration expires
        EventManager::get_instance().add_event_next_frame(next_event);
    }

    //Keep the event in the queue until its duration expires
    return true;
});
```

***

# Object Manager
##Overview
The object manager is implemented and described in [object_manager.hpp](https://github.com/pyland/pyland/blob/master/src/object_manager.hpp) and [object_manager.cpp](https://github.com/pyland/pyland/blob/master/src/object_manager.cpp).  This class holds the database of all the objects in the game. It manages the objects and is used to unload them. Objects are given ids by the object manager and these ids start at one with zero indicating an invalid object. These object ids are generated in a thread safe manner.

**IMPORTANT** Object shared pointers should NEVER be stored in the game or engine. Instead, **object ids should be stored**. This allows correct destruction of the objects when a challenge is unloaded as then the reference count of the pointers will reach 0 and they will be destructed.
The shared pointers are to be used when an object needs to be manipulated, such as changing its properties. To get the pointer, use ObjectManager::get_instance().get_object<Type>(object_id);  Here the Type of the object can be any subclass of Object. This uses a dynamic pointer cast to return the required type of object.

***

# Rendering system
##Overview
The rendering system is built on top of Opengl ES 2.0. The main component is renderable_component which is implemented and commented in [renderable_component.hpp](https://github.com/pyland/pyland/blob/master/src/renderable_component.hpp) and [renderable_component.cpp](https://github.com/pyland/pyland/blob/master/src/renderable_component.cpp). 
This class holds all the references to the data needed to render the geometry. The idea is that this data is generated and then put into this object so that it then owns this data and is responsible for cleaning it up. When an object is rendered, this object's information is queried and used in the rendering loops.
For example, each object has a RenderableComponent and then in the MapViewer render loop, each one is fetched and then the data contained within it is used to draw the object. The aim is to separate the rendering code from the object and Map classes.

The rendering system uses a set of shaders which are managed by a shader manager. Additionally, textures are managed by a texture manager class.

The main game loop can be gound in [main.cpp](https://github.com/pyland/pyland/blob/master/src/maiin.cpp). and consists of the loop to keep the game alive whilst a challenge is running and then an inner loop which handles render and process events and input for the current challenge.


The image below shows the rendering sequence that occurs for a map, this is within MapViewer.
![The rendering sequence](https://github.com/pyland/pyland/blob/master/docs/images/map_render_sequence.png)


The image below shows what objects the map viewer makes use of to render the game.
![The map viewer references](https://github.com/pyland/pyland/blob/master/docs/images/map_viewer_references.png)


***

# Additional Important Classes
Below is the set of important classes
## Map
The Map object holds all the data needed to render the map such as the map's layers and collision detection information.

## MapViewer
The MapViewer objects takes a map and renders it and all of the objects associated with it.

## MapObject
This object is used to represent anything which can be rendered onto a map. It holds information such as the position and status of the object and also generates the object's vertex and texture data, before passing it onto its renderable component. MapObjects can be programmed through user-written scripts but cannot be selected by the user. This means that they can be used to write AI such as NPCs.

## Sprite
This object is used to represent characters that the player can play as. That is, the player can select then in-game and take manual control of them.

## Challenge
This is the base class for all challenges. All challenge need to inherit from this base class as it contains the necessary initialisation and destruction code to enable loading and unloading of challenges from the engine. Challenges are identified by an index (0-indexed) and are selected by specifying this index, see the function pick_challenge.

## Engine
This static class provides the API for python scripts to make use of. It also holds some static data fields which are needed globally in the engine. Python scripts should only try to make changes to game state through this API. The API calls should modify game state using events, to achieve thread safety - as described in the Event Manager section of this document.
