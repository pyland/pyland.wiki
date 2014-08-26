The following is an example of how objects are created and added to the engine and a map to render.

To create a character object:

    shared_ptr<Character> new_character = make_shared<Character>();
    new_character->set_name("John");
    new_character->set_x_position(start_x);
    new_character->set_y_position(start_y);


To add a character to the object manager:

`    ObjectManager::get_instance().add_object(new_character);`

To add an object to the current map

 `   Engine::get_map_viewer()->get_map()->add_character(new_character->get_id());`
    
To set the map to focus on this character (scroll the map with its movement)

**IMPORTANT** Object shared pointers should NEVER be stored in the game or engine. Instead, object ids should be stored. This allows correct destruction of the objects when a challenge is unloaded as then the reference count of the pointers will reach 0 and they will be destructed. The shared pointers are to be used when an object needs to be manipulated, such as changing it's properties. To get the pointer, use ObjectManager::get_instance().get_object(object_id); Here the Type of the object can be any subclass of Object. This uses a dynamic pointer cast to return the required type of object.

   ` Engine::get_map_viewer()->set_map_focus_object(new_character->get_id());`
