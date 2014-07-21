
The following is an example of how objects are created and added to the engine and a map to render.

To create a character object:

    `shared_ptr<Character> new_character = make_shared<Character>();`
    `new_character->set_name("John");`
    `new_character->set_x_position(start_x);`
    `new_character->set_y_position(start_y);`


To add a character to the object manager:

`    ObjectManager::get_instance().add_object(new_character);`

To add an object to the current map

 `   Engine::get_map_viewer()->get_map()->add_character(new_character->get_id());`
    
To set the map to focus on this character (scroll the map with its movement)

   ` Engine::get_map_viewer()->set_map_focus_object(new_character->get_id());`
