# Runtime Compiled C & C++ Solutions
We believe RCC++ is a good overall standard C++ approach to runtime editing of code which is easy to use, available across a number of platforms and relatively easy to port. There are however a few alternative implementations for compiling C++ at runtime.

## Commercial solutions
* [Live++](https://liveplusplus.tech/) from [Stefan Reinalter](https://twitter.com/molecularmusing)  a generic tool for live coding of C/C++ applications is available, Live++ supports MSVC, Clang, LLD, Windows, Xbox Series X|S and PlayStation 5. Live++ ships with UE 4.22 and is free for all UE4 developers.
* [Recode](http://www.indefiant.com/); a Visual Studio plugin developed by an ex-Crytek colleague.
* [Hot Reload from Unreal Engine 4](https://www.unrealengine.com/products/unreal-engine-4). 
* The [JUCE](https://www.juce.com/) C++ cross-platform framework has a project management tool called [The Projucer](https://www.juce.com/features) which has an Instant Compilation Environment engine (the ICE engine).
* [C++ Hot Reload](http://www.hotreload.tech/) advertises a real time multi-platform tool for PC/Mac, iOS, Android, embedded devices and consoles.
* Visual Studio has Edit & Continue, but this has issues with doing much of any reasonable scope.


## Open Source Libraries
* RCC++ (you're here).
* [blink - A tool which allows you to edit source code of any C++ project live at runtime](https://github.com/crosire/blink) BSD- 2-clause licensed from [Patrick Mours](https://github.com/crosire)
* [cr.h A Simple C Hot Reload library](https://fungos.github.io/blog/2017/11/20/cr.h-a-simple-c-hot-reload-header-only-library/) open source C implementation from [Danny Grein](https://github.com/fungos), with [code on Github](https://github.com/fungos/cr)
* There's a plugin for Visual Studio called [Alcantarea](http://primitive-games.jp/alcantarea/), now [open source on Github](https://github.com/i-saint/Alcantarea).
* The author of Alcantarea, @i-saint, has an open source dynamic patcher for Runtime C++ editing https://github.com/i-saint/DynamicPatcher
* [An RCC++ implementation has been added to the Urho3D](http://urho3d.prophpbb.com/topic308.html) permissively licensed game engine on the [RCCpp branch](https://github.com/pamarcos/Urho3D/tree/RCCpp).
* [Runtime Compiled C++ in Maya tutorial and code](https://sonictk.github.io/maya_hot_reload_example_public/) from [Siew Yi Liang](https://twitter.com/ylsiew) shows how to develop a live C++ coding Maya plugin.
* A simple single file live code project exists for openFrameworks https://github.com/mazbox/livecode-cplusplus
* [CToy, an interactive C99 coding environment based on TCC](https://github.com/anael-seghezzi/ctoy#ctoy).
* CERN has a [JIT C++ compiler made using Clang/LLCM called Cling](http://root.cern.ch/drupal/content/cling).
* Project Jupyter, a multi-language interactive computing environment now has [an interactive C++ workflow](https://blog.jupyter.org/interactive-workflows-for-c-with-jupyter-fe9b54227d92) based on Cling.
* [Read-Compile-Run-Loop](https://github.com/onqtam/rcrl) - tiny and powerful interactive C++ compiler (REPL)
* [Qt Interactive Coding](https://github.com/martinky/qt-interactive-coding) - a simple cross-platform library to automate the process of compilation and execution of C++ code from within a running Qt application from @martinky
* [Interactive C](https://github.com/procedural/c_interactive) a simple interactive programming example in C.
* [jet-live](https://github.com/ddovod/jet-live) - c++ hot code reload for linux and macos
* [Project Island](https://github.com/tgfrerer/island) - Project Island is an experimental Vulkan renderer/proto-engine for Linux, written in C/C++. Island has hot-reloading for c/c++ application code, GLSL shader code, and renderer's own core modules.

## Blog posts
* Don Williamson mentions that Splinter Cell had live editing of C++ code in this article on [reflection](http://donw.io/post/reflection-cpp-2/).
* the [Bitsquid engine](http://www.bitsquid.se/) has hot reloading of game dlls.
* The Molecular Engine has implemented a [similar system](http://molecularmusings.wordpress.com/2013/08/27/using-runtime-compiled-c-code-as-a-scripting-language/).
* Casey Muratori's Handmade Hero's project shows a simple and powerful method for runtime compilation of C code (which should also work with C++) https://www.youtube.com/watch?v=xrUSrVvB21c.
* Chris Wellons has been blogged about both [using libraries for hotloading of C on Linux](http://nullprogram.com/blog/2014/12/23/), [code on Github](https://github.com/skeeto/interactive-c-demo) and [hotpatching C functions](http://nullprogram.com/blog/2016/03/31/).
* Michael Chourdakis wrote and article on Code Project about [HotPatching](https://www.codeproject.com/Articles/1043089/HotPatching-VERY-Deep-Inside).
* [Randy Gaul](https://github.com/RandyGaul) discusses [Runtime Compiled C++ with regards to writing game engines](http://www.randygaul.net/2017/02/24/writing-a-game-engine-in-2017/), with a [working example on Github](https://github.com/RandyGaul/C-Hotloading).
* [Tomasz Stachowiak‏](https://twitter.com/h3r2tic) discusses [how to directly load .obj files on Windows, and how to manually link DLLs at runtime](https://h3.gd/how-not-to-use-dlls/)
* [Niklas Gray](https://twitter.com/niklasfrykholm) discusses [how The Machinery handles hot reloading of plugin DLLs](http://ourmachinery.com/post/dll-hot-reloading-in-theory-and-practice/).
* [Timothy Lottes](https://twitter.com/TimothyLottes) posted outlining his current [Runtime Edit Reload Continue process](https://timothylottes.github.io/20180216.html) *link broken*.
* [Tim Gfrerer](https://twitter.com/tgfrerer) author of [Project Island](https://github.com/tgfrerer/island) experimental Vulkan renderer/proto-engine with hot reloading wrote about [Callbacks and Hot-Reloading: Must JMP through extra hoops](https://poniesandlight.co.uk/reflect/callbacks_and_hot_reloading/).
* [RCC++ Blog on Enkisoftware](https://www.enkisoftware.com/devlog-rcc++).

## Other
* [Easy::jit](https://github.com/jmmartinez/easy-just-in-time) is a just-in-time compiler for C++ using LLVM by Juan Manuel Martinez Caamaño [jmmartinez](https://github.com/jmmartinez/) and Serge Guelton (serge_sans_paille). This doesn't allow full source changes, only the ability to compile in parameters to functions.

