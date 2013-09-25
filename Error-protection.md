It's easy to make a mistake when editing code, so we have developed a system to provide error recovery.

In order to protect a given section of code from errors, encapsulate it in a class derived from **RuntimeProtector**:

    struct ExampleProtection : public RuntimeProtector
    {
         virtual void ProtectedFunc()
         {
              // code here is protected
         }
    } g_Protected;

This can then be safely called via:

    pRuntimeObjectSystem->TryProtectedFunction( &g_Protected );

To re-enable the protected function (for example after a compile has completed), call the g_Protected.ClearExceptions();
