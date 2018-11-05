CMake is a build script that is used to build the Maestro server. 

### General 

The simplest file would look something like this:

~~~
cmake_minimum_required(VERSION 2.8)
project(exampleProject)
add_executable(example main.c)
install(TARGETS example DESTINATION bin)
~~~


### Build process

The build process takes place in two stages. First, standard build files are created from config files and then the platform's native build tools are used for the actual build itself. 

### File layout

The file should be pretty self explanatory for most common uses. For example to create a library you can write:
~~~
add_library(util
  src/util.c
  inc/util.h
)
~~~

And to add files to an executable: 

~~~
add_executable(TEServer
  src/main.c
  src/logger.c
  src/messagehandler.c
  etc...
)
~~~

and to link it with a library. 

~~~
target_link_libraries(TEServer util)
~~~

