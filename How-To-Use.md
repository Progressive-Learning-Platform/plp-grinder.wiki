
## Running PLP-Grinder

Open up a terminal in the same folder as the grinder.exe or point to the directory that contains it.

There are several flags you can append to this:

1. -s / --src NAME. Where NAME is the path to the source file you are trying to compile. If no src is specified sampleData/BasicArithmatic.java is used.

2. -d / --dest NAME. Where NAME is the path to the root output folder. This is set to output/ by default. Specify your output directory with no /.
3. -a / --annotate BLANK. Where BLANK is nothing! This flag will annotate the outputted assembly file with what is going on. 
4. -m / --map BLANK. Where BLANK is nothing! This flag with enable mapping of line numbers from Java source to output asm source.

So a sample execution might be:

grinder.exe -s BasicArithmatic.java 

If you just want to run the .exe by double clicking on it make sure you have sampleData/BasicArithmatic.java
