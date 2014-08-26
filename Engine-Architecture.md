## Event System
The event System makes use of C++11 lambda functions. It's implementation is thoroughly commented in [event_manager.hpp](https://github.com/pyland/pyland/blob/master/src/event_manager.hpp) and [event_manager.cpp](https://github.com/pyland/pyland/blob/master/src/event_manager.cpp). This documentation describes the system.

The event system uses two queues, one for the current frame and one for the next frame.

![The two event queues](https://github.com/pyland/pyland/blob/master/docs/images/event_queues.png)

The events are held in a FIFO queue. The event manager makes no distinction between timed events and normal events. Instead, the add_timed_event function creates a wrapping lambda function around the supplied event. This wrapper is responsible for calculating how long the event has left to run and handles adding it to the next frame (or not if the event wishes to prematurely terminate).

![An example event queue](https://github.com/pyland/pyland/blob/master/docs/images/event_queue.png)

Below is a diagram showing what happens when process_events is called:
![The event sequence](https://github.com/pyland/pyland/blob/master/docs/images/event_sequence.png)

**Note: The event system has a flush function. This is used to empty both the current and next frame queues. If this is used to clear the event system after a challenge has completed, e.g. to load the next challenge, then all threads which are capable of adding to the event queue for the previous challenge need to be killed before calling flush. If this is not done, then a thread from the previous challenge could add an event, which may have references to destructed objects e.g. the map. This event will then be executed and will cause undefined behaviour. **

### The two event queues
### The event sequence
### Timed events
To use timed events, get an instance of the EventManager and then call it's add_timed_event function. This take a GameTime duration, in seconds, and then a lambda. This lambda takes a float, which is the total completion status of the event. When it reaches 1.0, the event has completed i.e, it's duration has expired. The event is called every frame so that if it wishes to terminate early it can. If the event wishes to be called again next frame, and it has still not completed, it should return true. If it wishes to be removed from the queue before it's duration has expired, then it should return false. This system allows you to build animation events that run for, say, one second and, each frame, the event is called. This allows it to update the in-game state. 
P
```C++
// Wait one second before triggering another regrowth.
EventManager::get_instance().add_timed_event(GameTime::duration(0.025), [this] (float completion) {
if (completion == 1.0) {
EventManager::get_instance().add_event_next_frame(regrow);
}
return true;
});
```
### An example event queue

# Object Manager
The object manager is implemented and described in [object_manager.hpp](https://github.com/pyland/pyland/blob/master/src/object_manager.hpp) and [object_manager.cpp](https://github.com/pyland/pyland/blob/master/src/object_manager.cpp).


### The rendering sequence
![The rendering sequence](https://github.com/pyland/pyland/blob/master/docs/images/map_render_sequence.png)
### The mapViewer references
![The map viewer references](https://github.com/pyland/pyland/blob/master/docs/images/map_viewer_references.png)