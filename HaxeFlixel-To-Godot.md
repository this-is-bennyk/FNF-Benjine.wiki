## How to do parallax like HaxeFlixel
For any ParallaxLayer you add to a ParallaxBackground, if you want it to act like it does in HXF, do the following:
1. Set the desired `scale`.
2. Calculate the offset:
    * x: `-640+(640*[x-value of scale])`
    * y: `-360+(360*[y-value of scale])`
Note that you can copy and paste this expression into the number field using your scale values.

## How to lerp like HaxeFlixel
Use `GodotX.get_haxeflixel_lerp([your lerp constant])`.

## How to do the thing Spirit does
Currently only for 2D AnimatedSprites.  
Create an instance of HXF_GhostTrail.tscn and make sure it is above the sprite you're trailing in the scene tree.  
You can set the following properties:
* _Lead Sprite Path_: Set the NodePath of the sprite to trail.
* _Initial Properties_: Names of the properties to set upon _ready() being called.
* _Updating Properties_: Names of the properties to set upon _ready() being called and update every frame.
* _Number of Trailsprites_: Number of sprites to render trailing the leader.
* _Update Delay_: The difference of time (in seconds) between each trailing sprite. The bigger is this, the farther behind every subsequent sprite is.
* _Start Alpha_: The transparency the first trailing sprite should start at.
* _Diff Alpha_: How much the alpha should decrease per trailing sprite.