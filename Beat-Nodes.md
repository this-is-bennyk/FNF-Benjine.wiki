Beat nodes are any node that inherit from `BeatNode.gd` or its derived classes. They automatically respond to the Conductor by performing an animation on a given interval of quarter notes when a song is playing.

It has the following properties:
* `anim_player_path`: NodePath to the AnimationPlayer to use for the idle animation. Assumes the animation player is a child of the node by default.
* `idle_anim_name`: Name of the animation to play every interval. By default, assumes an animation called `Idle`.  
Note: inheriting classes may ignore this property if they plan to use more than 1 animation for the idle.
* `idle_frequency`: The interval of quarter notes to play the animation on.  
Ex. 1 is every beat, 2 is every 2 beats, etc. A value of 0 means to stop animating to the beat of the music. Cannot be less than 0.
* `idle_offset`: The offset in quarter notes to shift the interval. No offset by default.  
Ex. A frequency of 2 and an offset of 1 means the beat node animates on every odd beat.

# Characters

Characters are any object inheriting from `Character.gd` or its derived classes. Any character can be a potential performer.