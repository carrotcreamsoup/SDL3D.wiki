To simplify and clarify the documentation, we have chosen some common ground:
* A [[Class|Class vs Module]] is an object that can be instantiated
* A [[Module|Class vs Module]] is an object that cannot be instantiated
* An ampersand after a class name means it is a reference to and it is not copied (think like C++). The Wiki will follow this syntax for the Lua docs even if the C++ function returns a pointer, for example.

  > Game& getGame()