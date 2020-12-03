## Precompiled Binaries

**MAC OSX/LINUX**
- there are mac and linux binaries included in the bins folder

- simply move them to the root QServ2020-main directory so QServ can access the config folder

- you can start a QServ server from the command line by executing `./qserv`

- if you wish to run the server in the background, and have the server log output to nohup.out, execute `nohup ./qserv &` instead

**Windows**
- currently, there are no Windows binaries for QServ2020


## Compilation Requirements 

**MAC OSX**
- xCode (gcc compiler): https://developer.apple.com/xcode/download/

- xCode command line tools: execute `xcode-select --install` from Terminal after xCode is installed

- CMake: https://cmake.org/download/

**LINUX**

 - install CMake from the command line terminal: `sudo apt-get install cmake`

 - install Zlib from the command line terminal: `sudo apt-get install zlib1g-dev`

 - install compiler from the command line terminal: `sudo apt-get install build-essential`

**WINDOWS**

- A windows version of QServ is available upon request

## Compilation Process

**MAC OSX/LINUX**

- execute `cmake .; make` from the command line terminal

**WINDOWS**

- You can compile with make for windows using this makefile: https://github.com/budspencer1/QServWindows/blob/master/src/Makefile_Windows.mak


