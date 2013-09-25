RCC++ is designed to work irrespective of the build system you use, so include directories need to be specified in code using **RuntimeObjectSystem::AddIncludeDir("path/to/includes/");**

A common way to include files in the source tree is to use something like:

    FileSystemUtils::Path basePath( __FILE__ );
    FileSystemUtils::Path includeDir = basePath.ParentPath() / "Include";
    m_pRuntimeObjectSystem->AddIncludeDir(includeDir.c_str());

This will work for a directory above the source file which you use this code in, FileSystemUtils::ParentPath() can be used to iterate down the directory structure for other tree structures.