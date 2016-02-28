_tl:dr_ Use the `:` for non-static members, and `.` for static members.

# Class
A Lua class is an object that can be instantiated (either from the engine or from Lua depending on the class). This is exactly like any other object-oriented language. You call its member functions (methods) using the `:` syntax and its member variables using the `.` syntax. You can also call static functions using the `.` syntax, since they do not modify the state:
```lua
local myGame = getGame() -- Instantiate a class
myGame:setName("My new game!") -- Call a method

local myVector = Vec3(1, 2, 1) -- Instantiate a class
myVector.x = 10 -- Modify a member variable

local myThing = SomeClass() -- Instantiate a class (I did not find an example, so I made up one)
myThing.staticFoo() -- Call the static function
```
# Module
A Lua module is an object that cannot be instantiated. It does not have a state. It can contain constants and static functions:
```lua
local engineVersion = Engine.Version
```