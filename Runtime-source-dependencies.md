Sometimes it's easier to add a source file dependency that create a library to use from RCC++. A runtime source dependency can be specified by using the following in a header:

    #include "RuntimeSourceDependency.h"
    RUNTIME_COMPILER_SOURCEDEPENDENCY;

This will cause compilation of the source file with the same name as the header file, but with the extension .cpp. Thus if the header with the above code in is called "myheader.h" the source file "myheader.cpp" will be compiled alongside any runtime modifiable code. We hope in future to add more general situations.

