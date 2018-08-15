# Overview of _shapes_
There are six shape blocks in GlowScript Blocks: _box_, _sphere_, _arrow_, _cylinder_, _ring_, & _helix_. In the [GlowScript documentation](http://www.glowscript.org/docs/VPythonDocs/index.html), these "shapes" are called "3D objects".

Each GlowScript shape has its own set of attributes. For example, _sphere_ has a radius, but _box_ does not; instead, _box_ has three dimensions length, height, and width that determine its size and shape. Both _sphere_ and _box_ have the _pos_ attribute, which represents the position of the object.

## Showing attributes of a shape block
Shape blocks have too many attributes to show at once because the block would become too large (vertically on the screen). The attributes are initially hidden. To view a shape's attributes, click on the (+) sign on the block.

![Plus sign on shape block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/shapes/plus_sign_on_shape.png)

The attributes menu appears below the (+) sign. 

![Click on the plus sign to see the attributes menu](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/shapes/click_on_plus_see_attr.png)

Attributes can then be dragged over into the white area and attached to the bottom of the chain. As the attributes are brought over, the block itself expands to show the additional attributes.

![Drag attributes over to make them appear on the block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/shapes/drag_attr_over.png)

Click on the (+) sign again to hide the attributes menu. 

The attribute is pre-loaded with default data for the unhidden attributes. The default data for any attribute for any shape is described in the [GlowScript documentation](http://www.glowscript.org/docs/VPythonDocs/index.html) for that shape.

![Shape block showing default data for unhidden attributes](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/shapes/shape_with_default_data.png)

## Editing data for shape attributes

To edit the data in the attribute, click on the numbers and change them by typing a new number. 

![Click on data to edit](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/shapes/click_on_data_to_edit.png)

Or, another block, like a variable block, that has been assigned a numerical value can be dragged into that spot inside the attribute data block. 

![Drag a variable number block into the data field](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/shapes/drag_var_block_into_attr_field_number.png)

If the attribute is a vector, then a variable that has been assigned to a vector can be dragged into that attribute spot on the shape block. 

![Drag a variable vector block into the data field](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/shapes/drag_var_block_into_attr_field_vector.png)

## Custom attributes
GlowScript directly interprets the _pos_ attribute as the position of the shape, but it does *not* directly interpret the attributes _vel_ (velocity), _acc_ (acceleration), _mass_, or _charge_ (electric charge) without any additional input from the user. These attributes are commonly needed in physics simulations. In GlowScript code, the user can easily add them as needed, but in GlowScript blocks, the user does not have this freedom, so commonly added attributes have been provided in the structure of GlowScript Blocks.

### vel
_vel_ requires a vector input and has the default value `vector(0, 0, 0)`.

### acc
_acc_ requires a vector input and has the default value `vector(0, 0, 0)`.

### mass
_mass_ requires a single number input and has the default value `0`.

### charge
_charge_ requires a single number input and has the default value `0`.

# Specific shapes
## box

[GlowScript help for _box_](http://www.glowscript.org/docs/GlowScriptDocs/box.html)

## sphere

[GlowScript help for _sphere_](http://www.glowscript.org/docs/GlowScriptDocs/sphere.html)

## arrow

[GlowScript help for _arrow_](http://www.glowscript.org/docs/GlowScriptDocs/arrow.html)

## cylinder

[GlowScript help for _cylinder_](http://www.glowscript.org/docs/GlowScriptDocs/cylinder.html)

## ring

[GlowScript help for _ring_](http://www.glowscript.org/docs/GlowScriptDocs/ring.html)

## helix

[GlowScript help for _helix_](http://www.glowscript.org/docs/GlowScriptDocs/helix.html)

