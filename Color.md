Colors are represented in GlowScript code as vectors, according to an [RGB model](https://en.wikipedia.org/wiki/RGB_color_model#Numeric_representations).

## color picker block
The *color picker* block is a visual representation of a set of three numbers that specify the color. 

[GlowScript help on color](http://www.glowscript.org/docs/GlowScriptDocs/color.html)

Click on the rectangle of color inside the color block to reveal some easily accessible color options in the color picker. 

The body of the color block is blue, like the [vector block](https://github.com/txst-per-group/Glowscript-Blocks/wiki/Vector#vector-block), because the color data is actually managed as a vector.

In the example below, to print the colors *white* and *red* means to print the vector code for each color.

## texture
Click on the current texture to reveal a menu of available textures.

[GlowScript help on textures](http://www.glowscript.org/docs/GlowScriptDocs/textures.html)

## scene color
The *scene color* block sets the color of the background in the 3D object display. Click on the colored rectangle to reveal some easily accessible color options in the color picker. 

A numerical vector can also be attached to the *scene color* block in place of the *color picker* block. Use this option if you know the RGB code for the precise color you want, especially if this color is not available in the *color picker* block.

Example:

This RGB vector results in a raspberry-beret color.

[GlowScript help on scene / canvas](http://www.glowscript.org/docs/GlowScriptDocs/canvas.html)