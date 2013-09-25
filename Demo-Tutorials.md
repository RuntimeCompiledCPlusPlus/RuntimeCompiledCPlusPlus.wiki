# Demo Tutorials
# Preconditions to all tutorials
* Follow the installation instructions in [[Getting started with Runtime Compiled C Plus Plus]]. Use example **SimpleTest** to ensure the **Pulse** simulation is running. 
* If possible, display **Source Browser** (Visual Studio, XCode, Eclipse or text editor) and **Pulse** side by side.

***
# Tutorial01: First steps
An introduction to **Runtime-Compiled C++**, this tutorial enables you to replicate the actions performed in the [First Steps](http://vimeo.com/26224634) video.
## Objective
Use **Runtime-Compiled C++** to change the colour of objects whilst the **Pulse** simulation is running.
## Steps
* In **Pulse**
    - Click on the screen to start the simulation  
 **=>** Rotating red objects (blood cells) are displayed
* In **Source Browser** 
    + Open **GameObject.cpp**
    + Search for keyword: _[Tutorial01]_
    + Uncomment _m_pRenMesh->SetColor( AUColor(1,1,1) );_  
(i.e. delete _//_ at the start of the code line)
    + Save **GameObject.cpp**  
 **=>** In **Pulse**, the objects’ colour has changed to white.

***
# Tutorial02: Crash Protection
Introducing **Runtime-Compiled C++** crash protection, this tutorial enables you to replicate the actions performed the [Crash Protection](http://vimeo.com/28445062) video. Due to an issue with GDB, this works best in Visual Studio, XCode, or a visual debugger which can use LLDB.
## Objective
Experience how **Runtime-Compiled C++** manages an unhandled exception.
## Steps
* In **Pulse**
    - Click on the screen to start the simulation  
**=>** Rotating red objects (blood cells) are displayed
* In **Source Browser** 
    - Open **GameObject.cpp**
    - Search for keyword: _[Tutorial02]_
    - Break the code: replace _m_pBehavior_ with _NULL_
    - Save GameObject.cpp  
 **=>** In **Source Browser**, an unhandled exception message is displayed  
 **=>** **Pulse** is frozen
* In **Source Browser**
    - Click _Continue_  
 **=>** In **Pulse**, the beacon icon shows an exclamation mark on a red background (small square in the bottom right-hand corner)
* In **Pulse**
    - Click the beacon icon  
**=>** The **Event Log** window opens, stating that an exception has been caught
    - Close the **Event Log**
* In **Source Browser**
    - Fix the code: replace _NULL_ with _m_pBehavior_
    - Save **GameObject.cpp**  
 **=>** **Pulse** resumes its original behavior: rotating blood cells are displayed  
 **=>** The beacon icon no longer shows an exclamation mark.

## Note
* If you're running 64bit Windows 7 with AVX support, you may find problems in general with seeing the stack in any 32bit program correctly, see [this article](http://www.altdevblogaday.com/2012/07/06/when-even-crashing-doesnt-work/) and [the follow up](http://www.altdevblogaday.com/2012/07/20/more-adventures-in-failing-to-crash-properly/) for more information. Running the 64bit version of the code appears to work well, and as of [August 2013 this issue should be fixed](http://randomascii.wordpress.com/2013/09/05/developers-rejoice-again/)

***
# Tutorial03: Include File Tracking
**Runtime-Compiled C++** handles changes to Include Files. This tutorial enables you to replicate the actions performed the [Include File Tracking](http://vimeo.com/44275176) video, with minor differences.
## Objective
Set up **Runtime-Compiled C++** to automatically handle include files. Change the behaviour of the objects (red cells) whilst the **Pulse** game is running.
## Steps
* In **Pulse**
    - Click on the button with a cog symbol, in the upper left-hand corner
    - Click _New Game_
* In **Source Browser**
    - Open **BB_Individual_RBC.h**
        + Search for keyword: _[Tutorial03]_
        + Uncomment _SERIALIZE(visible_dangerous);_  
(i.e. delete _//_ at the start of the code line)
        + Uncomment _AUDynArray<ObjectId> visible_dangerous;_  
(i.e. delete _//_ at the start of the code line)
        + Save the file
    - Open **Behavior_RBC_Evade.cpp**
        + Search for keyword: _[Tutorial03]_
        + Uncomment the class _Behavior_RBC_Evade_  
(i.e. add _//_ in front of _/* Demo_)
        + Save the file
    - Open **BehaviorTree_RBC.cpp**
        + Search for keyword: _[Tutorial03]_
        + Uncomment the block _else if..._  
(i.e. add _//_ in front of _/* Demo_)
        + Uncomment the block _m_Behavior_RBC_Evade..._  
(i.e. delete _//_ at the start of the code line)
        + Uncomment the block _ConstructorId... m_Behavior_RBC_Evade;_  
(i.e. delete _//_ at the start of the code line)
        + Save the file
    - Open **Behavior_RBC_Base.h**
        + Search for keyword: _[Tutorial03]_
        + Uncomment the two lines _m_pPerception->GetPerceived..._ and _m_pPerception->AddPerceived_  
(i.e. add _//_ in front of _/* Demo_)
        + Save the file  
**=>** In **Pulse*, the red cells move away from the enemy (green).  
(Click _New Game_ again if the game ended)
* In **Pulse**
    - Click the beacon icon (small square in the bottom right-hand corner)  
**=>** The **Event Log** window opens
    - In the **Event Log**, scroll up  
**=>** The cpp source files which include the modified headers were recompiled, and are therefore listed in the **Event Log**.