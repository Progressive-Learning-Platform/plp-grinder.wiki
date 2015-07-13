![](http://plp.asu.edu/wp-content/uploads/2014/03/cropped-plp_logo11.png)

1. [What is PLP-Grinder](https://github.com/zcmoore/plp-grinder/wiki#what-is-plp-grinder)
2. [Why Use PLP-Grinder](https://github.com/zcmoore/plp-grinder/wiki#why-use-plp-grinder)
3. [PLP-Grinder Design Choices](https://github.com/zcmoore/plp-grinder/wiki#plp-grinder-design-choices)

## What is PLP-Grinder?

Learning assembly can be difficult for many people when first tackling it. PLP-Grinder is a program that aims to ease the transition to assembly. If someone is coming from a background of a higher level programming language, it would be beneficial to see how that code may compile/assemble into assembly! PLP-Grinder takes high level Java code from Java 7 or below and translates it to assembly!

## Why Use PLP-Grinder

PLP-Grinder takes a learning approach rather than the route of most compilers. It's commonplace for compilers to do complicated and fancy optimization tricks to speed up your code. But in doing so, it's natural for that code to become less readable. PLP-Grinder does not optimize the given code and instead, directly translates the code into assembly.

## PLP-Grinder Design Choices
In the pursuit of assisting learning PLP-Grinder does not support everything out of the Java 7 language. 