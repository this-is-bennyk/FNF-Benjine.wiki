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

# Note Events

Note events are a little bit stricter than game events. They must be defined in your level file with the following name convention:
```gdscript
func [hit/miss]_[note/sustain_part]_[event_name]_[performer](dir, strum_time):
    # Your code here

# Example of an already existing function:
func hit_note_default_player(dir, strum_time):
    hit_note_player(dir, strum_time)

# Example of something you could do:
func miss_sustain_part_enrage_opponent2(dir, strum_time):
    # Some event here
```

## How to Create Note Events
To edit an existing note to call a function:
1. Go to the desired chart file, open the Lanes dictionary, and open the desired lane array.
2. Open the specific note array and find the note you wish to edit.
3. There are two ways you can do this:
    1. Create a new note scene that predefines the parameters you wish to change (better for custom notes). Then add that note to the lanes in your level and set the `note_type` value to the index of that custom note in your lanes.
    2. Add a key called `note_data` with a Dictionary (better for making regular notes call events). Within that dictionary, you can define any of the following keys:
        * `regular_hit_action`: Takes a string for the event to call upon the note being hit.
        * `sustain_hit_action`: Takes a string for the event to call upon each sustain part being hit.
        * `regular_miss_action`: Takes a string for the event to call upon the note being missed.
        * `sustain_miss_action`: Takes a string for the event to call upon each sustain part being missed.
        * `ai_miss`: Takes a bool for whether or not the computer performers should purposefully miss this note. (Good for doing something funny with opponents missing notes, or notes that the botplay AI should miss on purpose.)

[1]: if you're thinking "wow! it sucks to try and find what i'm looking for in this giant list of resource types!" yeah you're right. [this is a Godot problem, one that can hopefully be fixed](https://github.com/godotengine/godot-proposals/issues/18)