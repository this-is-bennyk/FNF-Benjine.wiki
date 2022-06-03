There are several types of events in the Benjine, but all follow a general premise: they call a function in the current level file at a given time.

# GameEvents

GameEvents are events separate from the chart and processed immediately after notes every frame.

## Types

### Onetime Events (GameEvent)
Events that only happen once and never again. They are the basis for other types of events.

### Repeating Events (RepeatingGameEvent)
Events that happen over and over on a regular basis. (ex. the train in Pico's week)

### Random Repeating Events (RandRepeatGameEvent)
Events that happen over and over on a random basis. (ex. the lightning in the Spooky Kids' week)

## How to Create GameEvents

Each event has an associated Info resource, with the exact same parameters. Levels parse lists of these Info resources.
To create events that the level will parse:
1. Create the function in your level file. If you're not ready to code it, temporarily put `pass` as the function block.
2. Create a ResourceList resource. For song-specific events, it is recommended to store them in the song folder it belongs to. For events general to the level, it is recommended to create this in a `data/week_name` folder.
3. Open it in the inspector and add a spot for the event by increasing the list size.
4. Right-click the empty spot and scroll until you find the event you're looking for.[1] **Note: be sure that every event in this list is of the same type. Do not mix and match onetime events with repeating events or some other combination, it will not work.**
5. Fill out the information relating to the event. Here's how to fill out the function reference arguments:  
    - _Funcref NodePath_: The path to the node to either call the event on or get the property of. To call a function on the level, leave this as the default value (the self NodePath).
    - _Funcref Property Path_: An optional path to the property of the node. MUST start with ":". Ex. `:characters:bf`
    - _Funcref Function Name_: Self-explanatory. Ex. `play_anim_for_quarters`
    - _Funcref Arguments_: The arguments to call the function with. MUST match the number of arguments the function takes (or less if there are default values).
6. Repeat for all events you wish to add. To create a list of events of a different type, create a new ResourceList resource.

[1]: if you're thinking "wow! it sucks to try and find what i'm looking for in this giant list of resource types!" yeah you're right. [this is a Godot problem, one that can hopefully be fixed](https://github.com/godotengine/godot-proposals/issues/18)