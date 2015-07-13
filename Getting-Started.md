## Content
1. [Getting PLP-Grinder](https://github.com/zcmoore/plp-grinder/wiki/Getting-Started#getting-plp-grinder)
2. [Building PLP-Grinder](https://github.com/zcmoore/plp-grinder/wiki/Getting-Started#building-plp-grinder)
3. [Running PLP-Grinder](https://github.com/zcmoore/plp-grinder/wiki/Getting-Started#running-plp-grinder)

## Getting PLP-Grinder

Two roads diverged in a yellow wood, and you must choose:

1. [Download the source + executable?](https://github.com/zcmoore/plp-grinder/wiki/Getting-Started#source--executable)
2. [Download only the executable?](https://github.com/zcmoore/plp-grinder/wiki/Getting-Started#executable-only)

## Download the source + executable
To get PLP-Grinder up and running you are going to need 2 things!

1. [Github Link](https://github.com/zcmoore/plp-grinder.git)
2. [Rust](http://www.rust-lang.org/)

You can use the git bash, or if you're on Windows [Windows Client](https://windows.github.com/), or if you're on mac [Mac Client](https://mac.github.com/).
Once you have either of those clients, you can hit the "Clone in Desktop" Button on our [Main Page](https://github.com/zcmoore/plp-grinder).

Once it is cloned, make sure to download Rust! You can download the Linux/Mac/Windows versions [here](http://www.rust-lang.org/install.html). Download the most stable version (i.e. not nightly or beta!). 

## Building PLP-Grinder

Once you have cloned it onto your computer. Open up a command prompt / terminal in the root directory of the repository.
type in cargo build.
This may take a while as it will have to download the dependencies!

Your all set stud. Skip on down to  [Running PLP-Grinder](https://github.com/zcmoore/plp-grinder/wiki/Getting-Started#running-plp-grinder)!

## Download only the executable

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

