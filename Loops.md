The *Loops* blocks for GlowScript Blocks are very similar to those in the original Google Blockly library. 

[Google Blockly help for Loops](https://github.com/google/blockly/wiki/Loops)

## rate

![rate block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/loops/rate.png)

The *rate* block requires a number as input. 
The *rate* block **must** be included for any loop that involves redrawing 3D objects.

[GlowScript help for *rate*](http://www.glowscript.org/docs/VPythonDocs/rate.html)

## count with

![count with block](https://github.com/txst-per-group/Glowscript-Blocks/blob/develop/images/loops/count_with_block.png)

(15 Aug 2018)
Beware!: The *count with* block works only when the counting increment (the last input, after 'by') is a whole number. We are working to address the issue, perhaps only by providing a more help message than "F.compile is not a function".