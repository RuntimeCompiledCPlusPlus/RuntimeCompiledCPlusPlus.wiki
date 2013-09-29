Idea's and Thoughts in no particular order (feel free to comment on these over at the [blog](http://runtimecompiledcplusplus.blogspot.com/) or the [RCC++ discussion group](http://groups.google.com/group/runtimecompiledcplusplus):


* Move all example code to examples.
* Add RCCpp:: namespace.
* Rename IObject to IRuntimeCompiled or similar, along with a few other similar name changes for consistency.
* Improve example SimpleTest app so that it has example features of all RCC++ functionality.
* Add further examples under their own git repo (so they don't need to be downloaded along with RCC++). Maintenance of these is an issue here so this may wait for the rest.
* Add DOxygen documentation.
* Improve default serialization, and provide example code for serialization to disk.
* Rename project from Aurora to RuntimeCompiledCpp or similar.
* Rename example SimpleTest to Pulse (since it's not simple).
* Add support for switching from release to debug at runtime, which can be useful for improved debugging.
* Add support for the [/d2Zi+ flag for improved debugging](http://randomascii.wordpress.com/2013/09/11/debugging-optimized-codenew-in-visual-studio-2012/) in VS2012