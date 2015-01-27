The compiler can be specified (not yet implement on Windows) by providing the location of the compiler through the function:

    RuntimeObjectSystem::SetCompilerLocation(const char* path, unsigned short projectId_ = 0 );

On POSIX systems the runtime compilation defaults to using the clang++ or g++ compilers on the current path, selecting the one used to compiler the RuntimeCompiler code. Setting the compiler location will override this selection. On Windows the default compiler is the MSVC compiler used to compile the code, or the closest MSVC compiler to that version found on the system.