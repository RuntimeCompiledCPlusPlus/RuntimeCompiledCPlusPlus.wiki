The RuntimeObjectSystem automatically searches for source files, attempting to discover them using:

1. The original location of the source.
2. A previously discovered source directory.
3. A directory which shares a common root with the executable.
4. A directory which shares a common root with a user provided directory through the **AddPathToSourceSearch** function.

A common root is a directory where part of the original source path matches the path from the common root. So if there is a common root _/projectfiles/myproject/_ and the original source file is _/aproject/source/source.cpp_ then the following matches could be found if they existed:

* _/aproject/source/source.cpp_
* _/projectfiles/myproject/aproject/source/source.cpp_
* _/projectfiles/myproject/source/source.cpp_
* _/projectfiles/myproject/source.cpp_
* _/projectfiles/aproject/source/source.cpp_
* _/projectfiles/source/source.cpp_
* _/projectfiles/source.cpp_
* _/source/source.cpp_
* _/source.cpp_

Developers can use the _RuntimeObjectSystem::FindFiles_ function to locate files. A common pattern is to use _FindFiles( __FILE__ )_ to locate the current source file, and then use this to construct a path relative to the source file.

_RuntimeObjectSystem::AddIncludeDir and _RuntimeObjectSystem::AddLibraryDir do not search for the paths provided, so these should be located prior to adding them. See the SimpleTest demo for example code.

A good practice is to provide developers a means to configure their source paths using **AddPathToSourceSearch**, either through configuration files or a dialogue box for example.