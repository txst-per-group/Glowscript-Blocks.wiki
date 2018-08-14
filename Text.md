# Making Text
## quotes block
Use the *quotes* block to create a string of text. 

Examples:

![quote letters](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/text/quote_letters.png)

![quote numbers](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/text/quote_numbers.png)

# Printing Text
## print
The *print* block includes an empty "shadow block" because a program without it would result in an error. The shadow block can be directly edited, or it can be replaced with a real quotes block or a different kind of block. 

Examples:

![print words](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/text/print_text.png)

prints: Ahoy, matey!

---

![print numbers](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/text/print_addition_text.png)

prints: 3 + 5

---

![print actual addition](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/text/print_actual_addition.png)

prints: 8

---

![print a vector](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/text/print_vector.png)

prints: <0, 2, 0>

---

![print vector attribute](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/text/print_vector_attribute.png)

prints: <0, 2, 0>

---

Shapes cannot be printed, but the data in their attributes usually can. A *shape* block will be rejected when the user attempts to connect it to a *print* block. 

[GlowScript help for print](http://www.glowscript.org/docs/GlowScriptDocs/text_output.html)

## print inline
The *print inline* block allows the user to print several pieces of data on one line.

Example:

![print inline](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/text/print_inline.png)

prints: The radius of the ball is 0.5 meters.