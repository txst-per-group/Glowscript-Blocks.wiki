# Math
[GlowScript help with math functions](http://www.glowscript.org/docs/VPythonDocs/math.html)
## single number

![sing num zero](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/sing_num_zero.png)

Enter an integer (positive, negative, or zero) or a decimal number. Fractions cannot be entered in this block.

![sing num dec](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/sing_num_dec.png)
![sing num neg](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/sing_num_neg.png)

## Arithmetic involving two inputs (number or vector)
Click the operator sign to select different options:
- \+ (add)
- \- (subtract)
- \* (multiply)
- / (divide)
- ^ (exponent)

![double input math block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/double_input_math_block.png)

### Arithmetic with more than two inputs
To combine more than two numbers in an arithmetic operation, multiple operation blocks must be assembled.

Example:

![order of ops](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/order_of_ops.png)

This compound block represents the compound operation `4 * (2 + 3)`, which is equal to `4 * 5`, or `20`. The inner block is computed first, just as though the operation were enclosed in parentheses.

### Vectors and numbers
The available operations in the menu will change according to the inputs that have been entered. The most efficient way (i.e., least number of mouse actions) to assemble an arithmetical operation involving one or more vectors is to **first** enter the inputs, and **then** select the operation.
#### Valid combinations
The following operations are mathematically valid.
- number + number (returns a number)

![n+n](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/n%2Bn.png)

- number - number (returns a number)

![n-n](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/n-n.png)

- number * number (returns a number)

![n*n](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/n*n.png)

- number / number (returns a number)

![n/n](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/n:n.png)

- number ^ number (returns a number)

![n^n](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/n%5En.png)

- vector + vector (returns a vector)

![v+v](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/v%2Bv.png)

- vector - vector (returns a vector)

![v-v](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/v-v.png)

- vector * number (returns a vector)

![v*n](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/v*n.png)

- number * vector (returns a vector)

![n*v](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/n*v.png)

- vector / number (returns a vector)

![v/n](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/v:n.png)

#### Invalid combinations
If the user attempts any of the following **invalid** mathematical operations, the operations available in the block menu will change according to the inputs that have been entered. For example, if the user attempts to divide a number by a vector, the vector will be accepted, but the *divide* symbol will be changed to *multiply*, which is valid. 
- anything / vector
- anything ^ vector
- vector * vector
- vector + number (or vice versa)
- vector - number (or vice versa)
## - (negative)

![neg block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/neg_block.png)

This block outputs a quantity that is the [additive inverse](https://en.wikipedia.org/wiki/Additive_inverse), or "opposite", of the input argument. The input may be a vector or a number. The block includes a "shadow block" with a 1 in it because a program with the negative sign without a number to follow it would result in an error. 

When the negative block takes a vector as an input, the result is also a vector (as indicated by the change in color of the negative block from turquoise to blue). The new vector is equal in magnitude to the original, but exactly opposite in direction. 

![neg vector](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/neg_vector.png)

## remainder

This block performs the [modulo](https://en.wikipedia.org/wiki/Modular_arithmetic) operation between two numbers, producing the remainder when one number is divided by another.
For example, 11 / 4 is 2 with a remainder of 3, so the block shown below would output 3.

![remainder block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/remainder_block.png)

## Arithmetic involving one number input

![single input arith](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/single_input_arith_block.png)

### square root
The square root block returns the [square root](https://en.wikipedia.org/wiki/Square_root) of any non-negative (zero or positive) number.
### absolute
The absolute block returns the [absolute value](https://en.wikipedia.org/wiki/Absolute_value) of any number.
### - (negative)
This block outputs a quantity that is the [additive inverse](https://en.wikipedia.org/wiki/Additive_inverse), or "opposite", of the input argument. The input may be a vector or a number.
### ln
The *ln* block returns the [natural logarithm](https://en.wikipedia.org/wiki/Natural_logarithm) of a non-negative (zero or positive) number.
### log10
The *log10* returns the base ten logarithm, or [common logarithm](https://en.wikipedia.org/wiki/Common_logarithm) of a non-negative (zero or positive) number. 
### e^
The *e^* block takes any number as input and returns the [mathematical constant e](https://en.wikipedia.org/wiki/E_(mathematical_constant)) raised to the power of the input number.
### ! (factorial)
The *!* block returns the [factorial](https://en.wikipedia.org/wiki/Factorial) of the input number. The input must be a non-negative integer (i.e., 0, 1, 2, 3...)
### 10^
The *10^* block takes any number as input and returns [10 raised to the power](https://en.wikipedia.org/wiki/Power_of_10) of the input number.

## Trigonometry
### trigonometric functions

![trig functions](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/trig_fns_block.png)

The [trigonometric functions](https://en.wikipedia.org/wiki/Trigonometric_functions) block returns the *sin*, *cos*, *tan*, *asin*, *acos*, *atan* of any number. The functions *asin*, *acos*, and *atan* are [inverse trigonometric functions](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions). In the case of *sin*, *cos*, or *tan*, the input number is assumed to be in [radians](https://en.wikipedia.org/wiki/Radian). In the case of *asin*, *acos*, or *atan*, the output number is in radians. 
### radians

![radians block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/radians_block.png)

The radians block takes a number of [degrees](https://en.wikipedia.org/wiki/Degree_(angle)) as input and returns the equivalent number of [radians](https://en.wikipedia.org/wiki/Radian). The menu inside the block can be changed to degrees, in which case the block takes a number of radians as input and returns the equivalent number of degrees.
## Miscellaneous
### special constant

![math spec const](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/math_spec_const.png)

The special constant block provides quick access to commonly-used special mathematical constants: [pi](https://en.wikipedia.org/wiki/Pi), [e](https://en.wikipedia.org/wiki/E_(mathematical_constant)), [phi](https://en.wikipedia.org/wiki/Golden_ratio), [square root of 2](https://en.wikipedia.org/wiki/Square_root_of_2), and square root of one half.
### random fraction

![random fraction](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/random_fraction.png)

The random fraction block generates a random decimal number between 0 and 1.
### math logic

![math logic](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/math_logic.png)

The math logic block evaluates the truth of the mathematical statement that is constructed and returns a Boolean `True` or `False`. The user inputs a number on the left and selects a condition using the pull-down menu on the right. 
### round

![round block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/math/round_block.png)

The round block takes a number as input and [rounds](https://en.wikipedia.org/wiki/Rounding) it, returning the rounded number. The user can select *round*, *round up*, or *round down* using the block menu. If *round* is selected, the number will be rounded to the nearest integer.