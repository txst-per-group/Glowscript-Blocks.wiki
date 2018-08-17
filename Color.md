Colors are represented in GlowScript code as vectors, according to an [RGB model](https://en.wikipedia.org/wiki/RGB_color_model#Numeric_representations).

## color picker
The *color picker* block is a visual representation of a set of three numbers that specify the color. 

Click on the rectangle of color inside the color block to reveal some easily accessible color options in the color picker. 

![color picker](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/color/color_picker.png)

### color is a vector, in a way

The body of the color block is blue, like the [vector block](https://github.com/txst-per-group/Glowscript-Blocks/wiki/Vector#vector-block), because the color data is actually managed as a vector.

In the examples below, to print the colors *white* and *red* means to print the vector code for each color.

![print white](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/color/print%20white.png)

The printed result is:

<1, 1, 1>

![print red](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/color/print%20red.png)

The printed result is:

<1, 0, 0>

[GlowScript help for color](http://www.glowscript.org/docs/GlowScriptDocs/color.html)

## texture
Click on the current texture to reveal a menu of available textures.

![textures](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/color/textures.png)

[GlowScript help for textures](http://www.glowscript.org/docs/GlowScriptDocs/textures.html)

## scene color
The *scene color* block sets the color of the background in the 3D object display. Click on the colored rectangle to reveal some easily accessible color options in the color picker. 

![scene color picker](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/color/scene_color_picker.png)

Alternatively, a numerical vector may be attached to the *scene color* block in place of the *color picker* block. Use this option if you know the RGB code for the precise color you want, especially if this color is not available in the *color picker* block.

![scene color vector](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/color/scene_color_vector.png)

Example:

This RGB vector results in a raspberry-beret color.

[GlowScript help for scene / canvas](http://www.glowscript.org/docs/GlowScriptDocs/canvas.html)