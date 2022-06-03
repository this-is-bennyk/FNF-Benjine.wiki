Here's a list of all custom-made tools in the Benjine to assist in porting FNF-style assets to the Benjine.  
Note: there are more tools than what's listed here, but they are either incomplete or one-off deals like generating the font sheets. Therefore, I'm not documenting them.

# Graphics

## XML To SpriteFrames

XML_To_SpriteFrames.tscn assists in converting an Adobe Animate-generated animation file to Godot's SpriteFrames resource for AnimatedSprites.  
Input parameters for the following variables, run the scene with F6, then reload the project (for some reason, this is required. Idk why yet).

* _Load Path_: Path to the image and XML. Input the entire resource path EXCEPT for the extension. Assumes that the XML and image have the same name and that the image ends in .png.  
Ex. res://packages/fnf/characters/daddy_dearest/DADDY_DEAREST
* _XML Path_: If the XML is in a different place for some reason, you can use this variable to specify that. Input the entire resource path EXCEPT for the extension.
* _Save Path_: Path to the output SpriteFrames. Input a new resource path EXCEPT for the extension.  
Ex. res://packages/fnf/characters/daddy_dearest/Daddy_Dearest
* _Optimize_: Deprecated, and will be removed. Please leave it on. Why would you not want to optimize the file?

## XML To Textures

XML_To_Textures.tscn assists in converting an Adobe Animate-generated animation file to individual texture files.  
Input parameters for the following variables, and run the scene with F6.

* _Load Path_: Path to the image and XML. Input the entire resource path EXCEPT for the extension. Assumes that the XML and image have the same name and that the image ends in .png.  
Ex. res://packages/fnf/characters/daddy_dearest/DADDY_DEAREST
* _Save Path_: Start of the path for all output files. Input a new resource path, where the name after the last "/" is what all textures will be prefixed with.  
Ex. res://packages/fnf/characters/daddy_dearest/Daddy_Dearest  
Result ex. res://packages/fnf/characters/daddy_dearest/Daddy_Dearest_idle0000.res  
* _Optimize_: Removes duplicate files if true. Deprecated, and will be removed. Please leave it on. Why would you want two of the same image?

## SpritePacker to SpriteFrames

SpritePacker_To_SpriteFrames.tscn assists in converting an SpritePacker animation file (a la Week 6) to Godot's SpriteFrames resource for AnimatedSprites.  
Input parameters for the following variables, run the scene with F6, then reload the project (for some reason, this is required. Idk why yet).

* _Load Path_: Path to the image and TXT. Input the entire resource path EXCEPT for the extension. Assumes that the TXT and image have the same name and that the image ends in .png.  
Ex. res://packages/fnf/characters/spirit/spirit
* _Packer Path_: If the TXT is in a different place for some reason, you can use this variable to specify that. Input the entire resource path EXCEPT for the extension.
* _Save Path_: Path to the output SpriteFrames. Input a new resource path EXCEPT for the extension.  
Ex. res://packages/fnf/characters/spirit/Spirit
* _Optimize_: Deprecated, and will be removed. Please leave it on. Why would you not want to optimize the file?

# Charting

## Chart Parser

ChartParser.tscn assists in converting JSON charts to Benjine's SongChart resource.  
Input parameters for the following variables, and run the scene with F6.

* _JSON Name_: The name of the JSON(s) to convert. Your song MUST be in `res://packages/(your mod name)/songs/(the JSON name)`.