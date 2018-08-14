# Vectors in GlowScript Blocks
Numerical data in GlowScript Blocks comes in two types: vector and number. 
## Vector block
A vector consists of three single numbers called components. Each component can be separately edited. 

![zero vector block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/vector/zero_vector_block.png)

Each component field can be filled with any combination of blocks that results mathematically in a single number.

![math op inside vec block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/vector/math_op_inside_vec_block.png)

## Colors of vector and number blocks
Vector blocks are blue, and number blocks are turquoise. They are different colors to help the user keep track of the two different types of data.

## Vector operations in the Vector menu
Mathematical operations that are unique to vectors are listed in the **Vector** menu. Other mathematical operations that can be used with vectors, but which are **not** unique to vectors, are listed under the **Math** menu. For example, to add two vectors, use the addition block, which is found in the **Math** menu. 

### Special vector operations involving one vector
To perform a special vector operation involving a single vector, grab the single vector operation block, and click on the operation name to see more operations. The block includes a "shadow block" with a zero vector in it because a program with a vector operation without a vector to follow it would result in an error. 

![single vec op block menu](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/vector/single_vec_op_block_menu.png)

### Special vector operations involving two vectors
To perform a special vector operation involving two vectors, grab the double vector operation block, and click on the operation name to see more operations. The block includes two "shadow blocks" with zero vectors in them because a program with a vector operation without a vector to follow it would result in an error. 

![double vec op block menu](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/vector/double_vec_op_block_menu.png)

### Operation blocks are colored according to the data they output
Regardless of whether there are one or two inputs into a vector operations block, or whether those inputs are vectors or numbers, the color of the main (or left-most block) indicates whether the output of an operation will be a vector or a scalar. For example, the result of a dot product of two vectors is a number, so the main block on top is turquoise. The result of a cross product of two vectors is a vector, so the main block on bottom is blue.

![colors of dot and cross product](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/vector/colors_of_dot_and_cross_product.png)

[GlowScript help for vector operations](http://www.glowscript.org/docs/VPythonDocs/vector.html)