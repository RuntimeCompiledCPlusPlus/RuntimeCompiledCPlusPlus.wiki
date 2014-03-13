The macro **RUNTIME_COMPILER_LINKLIBRARY** defined in RuntimeLinkLibrary.h is used to specify that the code requires this library. Note that this is in addition to specifying the library in your project settings, as we need the information at runtime.

The library string passed in is dependent on compiler/OS. On Windows, simply specify the library name. On OS X and Linux a library is specified using the -l syntax as per command line compiling. For frameworks  on OS X, the -framework option is required.

For example:

    #include "RuntimeLinkLibrary.h"
    #ifdef _WIN32
        RUNTIME_COMPILER_LINKLIBRARY( "opengl32.lib");
    #elif __APPLE__
        RUNTIME_COMPILER_LINKLIBRARY( "-framework OpenGL");
    #elif __linux
        RUNTIME_COMPILER_LINKLIBRARY( "-lOpenGL32");
    #endif

This is most conveniently done by adding this to a header file which you then include for each runtime modifiable source file which uses these libraries.

For libraries not on the compiler path, you need to add the path by calling **RuntimeObjectSystem::AddLibraryDir("/path/to/library/")**;

Library paths can be controlled [[Using ProjectIds and Projects]], for example:

    enum ePROJECTIDS
    {
        PROJECTID_DEFAULT = 0,
        PROJECTID_MODULE_AI,
        PROJECTID_MODULE_GAME,
        PROJECTID_MODULE_RENDERING,
        PROJECTID_MODULE_AUDIO,
        PROJECTID_MODULE_UI,
    };
    m_pRuntimeObjectSystem->AddLibraryDir("/path/to/library/");