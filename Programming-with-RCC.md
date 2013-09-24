RCC++ uses virtual functions so that behaviour can be swapped at runtime by changing the object.

Not all code needs to use virtual functions however, as include file tracking and runtime source dependencies can be used to extend the type of code which can be modified at runtime, however these increase turn-around times and need more care in using.

The Console Example project has a simple runtime modifiable class defined as follows.
### IUpdateable.h

    #pragma once

    #include "../../RuntimeObjectSystem/IObject.h"

    struct IUpdateable : public IObject
    {
	    virtual void Update( float deltaTime ) = 0;
    };

### RuntimeObject01.cpp:
    #include "../../RuntimeObjectSystem/ObjectInterfacePerModule.h"

    #include "../../RuntimeObjectSystem/IObject.h"
    #include "IUpdateable.h"
    #include "InterfaceIds.h"
    #include <iostream>


    class RuntimeObject01 : public TInterface<IID_IUPDATEABLE,IUpdateable>
    {
    public:
	    virtual void Update( float deltaTime )
	    {
		    std::cout << "Runtime Object 01 update called!\n";
	    }
    };

    REGISTERCLASS(RuntimeObject01);

The **IUpdateable** class defines an interface for the Update function. **TInterface<IID_IUPDATEABLE,IUpdateable>** is a template function which takes an enum and a class to derive from, adn implements the **GetInterace()** method for getting hold of a pointer to a particular interface (fast dynamic casting via an enum). The **REGISTERCLASS** macro registers the class with a constructor so that the runtime factory system can swap objects at runtime.