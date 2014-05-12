The macro **RUNTIME_COMPILER_LINKLIBRARY** defined in RuntimeLinkLibrary.h is used to specify that the code requires this library. Note that this is in addition to specifying the library in your project settings, as we need the information at runtime.

The library string passed in is dependent on compiler/OS. On Windows, simply specify the library name. On OS X and Linux a library is specified using the -l syntax as per command line compiling. For frameworks  on OS X, the -framework option is required.

For example:

Header file

    // RuntimeOpenGL.h
    #pragma once
    #include "RuntimeLinkLibrary.h"
    #ifdef _WIN32
        #include <GL/gl.h>
        RUNTIME_COMPILER_LINKLIBRARY( "opengl32.lib");
    #elif __APPLE__
        #include <OpenGL/gl.h>
        RUNTIME_COMPILER_LINKLIBRARY( "-framework OpenGL");
    #elif __linux
        #include <GL/gl.h>
        RUNTIME_COMPILER_LINKLIBRARY( "-lOpenGL32");
    #endif

Source file

    // Source file - RuntimeRenderer.cpp
    #include "RuntimeOpenGL.h"
    #include "IRenderer.h"
    #include "ObjectInterfacePerModule.h"

    class RuntimeRenderer : public IRenderer
    {
         //impelementation of RCC++ IRenderer interface which is based off RCC++ IObject
    };
    REGISTERCLASS( RuntimeRenderer  ); // must come after RUNTIME_COMPILER_LINKLIBRARY to pick these up


This is most conveniently done by adding this to a header file which you then include for each runtime modifiable source file which uses these libraries, as shown in the example above. Note that the RUNTIME_COMPILER_LINKLIBRARY  macro is picked up by the REGISTERCLASS macro and must come before it.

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
    m_pRuntimeObjectSystem->AddLibraryDir("/path/to/library/", PROJECTID_MODULE_GAME );