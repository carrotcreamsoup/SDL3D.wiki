Global contains all the functions that are laying around in the global Lua namespace.You need to call these functions without any class or module like so: `getGame()`

* [getGame](#getGame)

### <a name="getGame"></a>_[[Game]]&_ getGame()
Get the [[Game]] object of your whole game. You should call this once at the beginning and keep track of the object returned.