## Supported OS / Compilers:

- Linux, Windows, Mac OS X suported through cmake files (many thanks to user join_the_fun from reddit)
- MinGW is not supported in this repository, but a port exists here: https://github.com/BobSmun/RuntimeCompiledCPlusPlus/tree/MinGWw64_Support

Linux requires the following dependencies installed for the SimpleTest project:
- libfreetype6-dev
- [Dependencies for GLFW](https://www.glfw.org/docs/latest/compile_guide.html#compile_deps_wayland)
- g++, if you're already doing C++ development you should have this

Building the project is now via CMake only, but it should be relatively simple to add the RuntimeCompiled and RuntimeObjectSytem to your favourite build system after reading the `Aurora/CMakeLists.txt` file.

To use the CMake project, create a folder called build in the Aurora directory and run cmake from there followed by make: on Linux run "mkdir build && cd build && cmake .. && make" from Aurora dir.

## Sample Projects
* There are two examples: **SimpleTest** and **ConsoleExample**. If using Visual Studio, to run the **Pulse** demo, right click on the **SimpleTest** project and select _Set as StartUp Project_. Build and Run.
* See the [[Demo Tutorials]] page for how to reproduce the examples shown in the videos on our [blog](http://runtimecompiledcplusplus.blogspot.com/).