# Tutorials
# Preconditions to all tutorials
* The **Aurora.sln** project is open in **VisualStudio**.
* The **Pulse** simulation is running. 
* If possible, display **VisualStudio** and **Pulse** side by side.
# Tutorial01: First steps
An introduction to Runtime-Compiled C++, this tutorial enables you to replicate the actions performed in the [First Steps](http://vimeo.com/26224634) video.
## Objective
Use **Runtime-Compiled C++** to change the colour of objects whilst the **Pulse** simulation is running.
## Steps
* In **Pulse**, click on the screen to start the simulation
* => Rotating red objects (blood cells) are displayed.
* In **VisualStudio** open **GameObject.cpp**
* Search for keyword: _[Tutorial01]_
* Uncomment _m_pRenMesh->SetColor( AUColor(1,1,1) );_ 
(i.e. delete “//” at the start of the code line)
* Save **GameObject.cpp**
* => In **Pulse**, the objects’ colour has changed to white.
# Tutorial02: Crash Protection
Introducing **Runtime-Compiled C++** crash protection, this tutorial enables you to replicate the actions performed the [Crash Protection](http://vimeo.com/2844506) video.
## Objective
Experience how **Runtime-Compiled C++** manages an unhandled exception.
## Steps
* In **Pulse**, click on the screen to start the simulation
* Rotating red objects (blood cells) are displayed.
In VisualStudio open GameObject.cpp
Search for keyword: [Tutorial01]
Break the code: replace m_pBehavior with NULL.
Save GameObject.cpp
In VisualStudio, an unhandled exception message is displayed.
Pulse is frozen.
In VisualStudio, click Continue
In Pulse, the beacon icon shows an exclamation mark on a red background -!-
In Pulse, click the beacon icon.
The Event Log window opens, stating that an exception has been caught.
Close the Event Log.
In VisualStudio, fix the code: replace NULL with m_pBehavior.
Save GameObject.cpp
Pulse resumes its original behavior: rotating blood cells are displayed.
the beacon icon no longer shows an exclamation mark.
# Tutorial03: Include File Tracking
**Runtime-Compiled C++** handles changes to Include Files. This tutorial enables you to replicate the actions performed the [Include File Tracking](Include File Tracking) video.
##Objective
Set up Runtime-Compiled C++ to automatically handle include files. Change the behaviour of the objects (red cells) whilst the Pulse game is running.
##Steps
In Pulse, click on the button with a cog symbol, in the upper left-hand corner
Click New Game.
In VisualStudio open BB_Individual_RBC.h
Search for keyword: [Tutorial03]

Uncomment SERIALIZE(visible_dangerous); 
(i.e. delete “//” at the start of the code line)

Uncomment AUDynArray<ObjectId> visible_dangerous;
(i.e. delete “//” at the start of the code line)

Save BB_Individual_RBC.h
Open Behavior_RBC_Evade.cpp
Search for keyword: [Tutorial03]

Uncomment the class Behavior_RBC_Evade 
(i.e. add “//” in front of /* Demo)

Save Behavior_RBC_Evade.cpp
Open BehaviorTree_RBC.cpp
Search for keyword: [Tutorial03]

Uncomment the block else if...
(i.e. add “//” in front of /* Demo)

Save BehaviorTree_RBC.cpp
Open Behavior_RBC_Base.h
Search for keyword: [Tutorial03]

Uncomment the two lines m_pPerception->GetPerceived... and m_pPerception->AddPerceived 
(i.e. add “//” in front of /* Demo)

Save Behavior_RBC_Base.h
In Pulse, the red cells move away from the enemy (green). 
(Click New Game again if the game ended)

In Pulse, click the beacon icon
The Event Log window opens.
In the Event Log, scroll up
The cpp source files which include the modified headers were recompiled, and are therefore listed in the Event Log.