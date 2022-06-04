All levels in a basic mod in the Benjine inherit from `Level.gd`, similar to FNF's `PlayState.hx`.

# Basic Levels
To create a basic level, it is recommended to duplicate `Level2D` from the templates folder. This gives you BF, GF, and a HUD that are already set up for you.  
You can then customize the following export variables of the `Level`:
* _Performers_: Performers are characters that respond to notes being hit/missed in some shape or form. They are defined by a performer name and a character name. All performers are optional; leave the character name blank if you don't need to use it.
    * _Player_: The character that responds to the player's actions and step zone. There can only be one player (currently).
    * _AI_ (typically _Opponents_): A character / characters that respond to their corresponding step zone. There are typically 0-1 opponents, but you can have as many as you'd like if your character has more step zones.
    * _Metronome_: A character that responds to the player missing notes. There can be only one metronome (currently).
* _Characters_: Characters are any object that inherits from `Character.gd` that could be used as a performer. They are defined by a name and a NodePath to the character in the level. You MUST define all characters in a scene, even if they are not immediately in use at the start of the level. The exception is if you have no performers.
* _Step Zones_: Step zones are collections of lanes, taken from DDR terminology. Step zones are typically visible to the player, but not always (ex. Pico on the speakers in Week 7, or when middlescroll is on). They are defined by a name and a NodePath to the step zone. In order for the correct lane data from a chart to be matched with a step zone, their names MUST be the same.
* _HUD_: A node that shows the stats and health of the player. For 2D levels, it will typically also hold the step zones.
* _Default Position_: The fallback position for the camera if no performers exist.

The rest of the level is up to you / whoever's designing the levels. Take a look inside the `levels` folder in the `fnf` package for examples, as well as the [HaxeFlixel to Godot](https://github.com/this-is-bennyk/FNF-Benjine/wiki/HaxeFlixel-To-Godot) page for transitioning certain aspects of FNF to the Benjine.

# Advanced Levels
If you plan to have custom events or effects that require code in your level, the first thing you should do is extend the script of the level file BEFORE setting any of the above properties. This way, you don't have to deal with accidentally losing the data you set for `Level`'s export variables.

## Textboxes
Currently, modded textboxes aren't supported, but I will be fixing that asap