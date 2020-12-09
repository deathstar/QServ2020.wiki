**MAC OSX/LINUX**
- there are mac and linux binaries included in the QServ2020-main/bins folder

- simply move them to the root QServ2020-main directory so QServ can access the config folder

- configure server attributes in config/server-init.cfg

- execute `sudo su; chmod -R 777 config` to give QServ access to server-init.cfg, flagruns.cfg, modifier.cfg, and users.cfg. That way QServ can properly read and write to those files which is necessary for a lot of features and configurations to function correctly

- forward ports 28785 (starting port) and 28786 (ending port) using TCP and UDP to the internal IP address of the server computer. If you wish to run multiple game servers, or run the game server on a different port, change the serverport in config/server-init.cfg

- you can start a QServ server from the command line by executing `./qserv`

- if you wish to run the server in the background, and have the log output to nohup.out, execute `nohup ./qserv &` 

**Windows**
- currently, there are no Windows binaries for QServ2020, but they should be available soon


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

- install make: http://gnuwin32.sourceforge.net/downlinks/make.php

- follow instructions from section 34.2: "Update your PATH" on this website: http://stat545.com/make-windows.html

## Compilation Process

**MAC OSX/LINUX**

- execute `cmake .; make` from the command line terminal

**WINDOWS**

- You can attempt to compile with make for windows using this makefile, the recommended method is cross-compiling: https://github.com/budspencer1/QServWindows/blob/master/src/Makefile_Windows.mak


