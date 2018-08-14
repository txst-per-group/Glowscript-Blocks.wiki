# Math
[GlowScript help with math functions](http://www.glowscript.org/docs/VPythonDocs/math.html)
## single number
Enter an integer (positive, negative, or zero) or a decimal number. Fractions cannot be entered in this block.
## double-input arithmetic
Click the operator sign to select different options:
- \+ (add)
- \- (subtract)
- \* (multiply)
- / (divide)
- ^ (exponent)

### Vectors and numbers
The available operations in the menu will change according to the inputs that have been entered. The most efficient way (i.e., least number of mouse actions) to assemble an arithmetical operation involving one or more vectors is to **first** enter the inputs, and **then** select the operation.
#### Valid combinations
The following operations are mathematically valid.
- number + number (returns a number)
- number - number (returns a number)
- number * number (returns a number)
- number / number (returns a number)
- number ^ number (returns a number)
- vector + vector (returns a vector)
- vector - vector (returns a vector)
- vector * number (returns a vector)
- number * vector (returns a vector)
- vector / number (returns a vector)
#### Invalid combinations
If the user attempts any of the following **invalid** mathematical operations, the operations available in the block menu will change according to the inputs that have been entered. For example, if the user attempts to divide a number by a vector, the vector will be accepted, but the *divide* symbol will be changed to *multiply*, which is valid. 
- anything / vector
- anything ^ vector
- vector * vector
- vector + number (or vice versa)
- vector - number (or vice versa)
## - (negative)
This block outputs a quantity that is the [additive inverse](https://en.wikipedia.org/wiki/Additive_inverse), or "opposite", of the input argument. The input may be a vector or a number.
## remainder
This block performs the [modulo](https://en.wikipedia.org/wiki/Modular_arithmetic) operation between two numbers, producing the remainder when one number is divided by another.
For example, 11 / 4 is 2 with a remainder of 3, so the block shown below would output 3.
## single-input arithmetic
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
### !
The *!* block returns the [factorial](https://en.wikipedia.org/wiki/Factorial) of the input number. The input must be a non-negative integer (i.e., 0, 1, 2, 3...)
### 10^
The *10^* block takes any number as input and returns [10 raised to the power](https://en.wikipedia.org/wiki/Power_of_10) of the input number.

## Trigonometry
### trigonometric functions
The [trigonometric functions](https://en.wikipedia.org/wiki/Trigonometric_functions) block returns the *sin*, *cos*, *tan*, *asin*, *acos*, *atan* of any number. The functions *asin*, *acos*, and *atan* are [inverse trigonometric functions](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions). In the case of *sin*, *cos*, or *tan*, the input number is assumed to be in [radians](https://en.wikipedia.org/wiki/Radian). In the case of *asin*, *acos*, or *atan*, the output number is in radians. 
### radians
The radians block takes a number of [degrees](https://en.wikipedia.org/wiki/Degree_(angle)) as input and returns the equivalent number of [radians](https://en.wikipedia.org/wiki/Radian). The menu inside the block can be changed to degrees, in which case the block takes a number of radians as input and returns the equivalent number of degrees.
## Miscellaneous
### special constant
The special constant block provides quick access to commonly-used special mathematical constants: [pi](https://en.wikipedia.org/wiki/Pi), [e](https://en.wikipedia.org/wiki/E_(mathematical_constant)), [phi](https://en.wikipedia.org/wiki/Golden_ratio), [square root of 2](https://en.wikipedia.org/wiki/Square_root_of_2), and square root of one half.
### random fraction
The random fraction block generates a random decimal number between 0 and 1.
### math logic
The math logic block evaluates the truth of the mathematical statement that is constructed and returns a Boolean `True` or `False`. The user inputs a number on the left and selects a condition using the pull-down menu on the right. 
### round
The round block takes a number as input and [rounds](https://en.wikipedia.org/wiki/Rounding) it, returning the rounded number. The user can select *round*, *round up*, or *round down* using the block menu. If *round* is selected, the number will be rounded to the nearest integer.