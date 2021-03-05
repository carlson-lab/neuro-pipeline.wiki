# Circos

## Official Documentation Location
- http://circos.ca/

## Installation Guide

### Linux

1. Open terminal (`Ctrl-Alt-T`) and run `sudo apt-get update`
2. run `sudo apt-get install circos`
3. run `circos` - error messages will likely appear indicating which packages need to be installed
4. Install missing dependencies
     - `sudo cpan` to open the cpan terminal for installing new perl modules
     - `cpan$ install Missing::Module`
5. To test installation 
     - Download and unzip the [current version of circos repository](http://circos.ca/software/download/)
     - Navigate to the example folder in circos and `./run` to check that the demo .svg and .png files are made

### Windows

1. Download and install Windows Subsystem for Linux and follow the linux tutorial :)