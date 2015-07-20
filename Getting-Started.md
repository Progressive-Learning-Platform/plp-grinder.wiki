## Getting PLP-Grinder

To get started **using** PLP-Grinder, you'll need three things:

1. The latest version of the Grinder executable, which can be found [here](https://github.com/zcmoore/plp-grinder/releases).
2. A PLP assembler (V5 or higher) to run your compiled code. PLPTool is a readily available option, and can be downloaded [here](http://wmulia.org/plptool/).
3. Java source code. You should write this yourself, but we also have a [sample program](https://github.com/zcmoore/plp-grinder/tree/master/sampleData) for your convenience.

To start **contributing** to the Grinder project, you may need a bit more. If you want a quick and easy way to help without writing code, you can use Grinder, and report any bugs you find, or suggest features you'd like to see. Also check out our How to Help page for more information. If you want to help by contributing code, you'll need the following:

1. Rust. Grinder is built using Rust V1.1.0 and PLP assembly. You can install Rust [here](http://www.rust-lang.org/). If you're new to Rust, you can get started [here](http://rustbyexample.com/).
2. A PLP assembler. You'll need this to test your code before pulling it in.
3. The [source code](https://github.com/zcmoore/plp-grinder). We recommend forking the repository.

## Building the Project

Grinder uses Cargo as our build tool. Once you've cloned the repo on your local machine, navigate to the root directory (the one with a "Cargo.toml" file) and execute the command "cargo build"

The resulting executable will be created in the "target" directory