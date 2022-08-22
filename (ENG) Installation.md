To install kakashi you can download binary [from there](https://github.com/Ddedinya/kakashi/releases), or compile kakashi yourself using the instructions in [readme](https://github.com/Ddedinya/kakashi/blob/master/README.md).

### Launch on Windows
After compiling or downloading and unpacking the archive with the finished binary, rename the config_sample folder to config and just run akashi.exe.

### Launch on Linux
First you need to install Qt5 and Qt5 WebSockets for kakashi to work.

For example:
Ubuntu 20.04/Debian 10: `apt-get install qt5-default libqt5websockets5`
Ubuntu 22.04/Debian 11 and higher: `apt-get install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libqt5websockets5`

Next, after compiling or installking and unpacking archive with ready binary rename file config_sample and start akashi file through terminal FROM UNDER THE FOLDER WITH THE SAME FILE. 

NOTE! To run kakashi in the background, you can use the following command: `nohup ./akashi &` 
