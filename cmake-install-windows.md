
1. Download install  [cmake win32](https://cmake.org/download/)

1.1  Add PATH during installation


2. Download + install  [mingw-w64](http://mingw-w64.yaxm.org/doku.php/download/mingw-builds)

2.1  Next -> Next -> Next ... all default

2.2  Add mingw-w64 to PATH using cmd

`setx /M PATH "%PATH%;C:\Program Files (x86)\mingw-w64\i686-8.1.0-posix-dwarf-rt_v6-rev0\mingw32\bin"`

3. Create folder "**Abc**"

3.1 in folder create  main.c or main.cpp

3.2 in folder create  CMakeLists.txt

`project(app)`

`cmake_minimum_required(VERSION 2.6)`

`set(SOURCES main.c)`

`add_executable(test ${SOURCES})`

4. in cmd

`cmake Abc -G "MinGW Makefiles"`

5. run application

`test.exe`