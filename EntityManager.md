This class keeps track of all entities (classes derived from [[Entity]]). Anything in here will automatically be updated each step.

# _[[Class|Class vs Module]]_ EntityManager
* [getGameCamera](#getGameCamera)
* [addObject](#addObject)
* [removeObjectByIndex](#removeObjectByIndex)
* [removeObject](#removeObject)
* [getObjects](#getObjects)
* [addLight](#addLight)
* [removeLightByIndex](#removeLightByIndex)
* [removeLight](#removeLight)
* [getLights](#getLights)
* [setPhysicsTimePerStep](#setPhysicsTimePerStep)
* [getPhysicsTimePerStep](#getPhysicsTimePerStep)
* [getLights](#getLights)

### <a name="getGameCamera"></a>_[[Camera]]&_ getGameCamera()
Get the camera displaying on the screen.

### <a name="addObject"></a>_bool_ addObject(_[[Object]]&_ object)
Add an object to the manager. It will not be copied, but of course you don't need to worry about deconstructing from Lua; it will cause no harm whatsoever. Returns false on failure.