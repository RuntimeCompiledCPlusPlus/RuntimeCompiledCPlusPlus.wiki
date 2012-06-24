To integrate to your own codebase, you will need to include the following projects:

* RuntimeCompiler_VS2010
* RuntimeObjectSystem

For a basic integration which doesn't include passing interfaces to your engine through a systems table, and also lacks support for error handling via runtime exceptions, see the ConsoleExample. The SimpleTest shows a more complete integration to a simple game engine.
  
To add support for new compilers or operating systems you'll need to alter or add a compiler based on the Compiler.h header, and for new operating systems add a file monitor based on the IFileMonitor.h header.
  
The RuntimeObjectsystem could optionally be replaced with your own system should you desire a different methodology, for example function based.