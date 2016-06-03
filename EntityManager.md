This class keeps track of all entities (classes derived from [[Entity]]). Anything in here will automatically be updated each step and be rendered if possible.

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

### <a name="getGameCamera"></a>_[[Camera]]&_ getGameCamera()
Get the camera displaying on the screen.

### <a name="addObject"></a>_bool_ addObject(_[[Object]]&_ object)
Add an object to the manager. It will not be copied, but of course you don't need to worry about deconstructing from Lua while it is in the entity manager. [[Returns false on failure|Notes#errorHandling]].

### <a name="removeObjectByIndex"></a>_[[Object]]&_ removeObjectByIndex(_unsigned int_ [[index|Indices]])
Remove an object from the manager. **[[The index is 0-based!|Notes#indices]]** Returns a reference to the removed object.

### <a name="removeObject"></a>_bool_ removeObject(_[[Object]]&_)
Remove an object. [[Returns false on failure|Notes#errorHandling]].

### <a name="getObjects"></a>_{[[Object]]}&_ getObjects()
Get an array of all objects.

### <a name="addLight"></a>_bool_ addLight(_[[Light]]&_ light)
Add a light to the manager. It will not be copied, but of course you don't need to worry about deconstructing from Lua while it is in the entity manager. [[Returns false on failure|Notes#errorHandling]].

### <a name="removeLightByIndex"></a>_[[Light]]&_ removeLightByIndex(_unsigned int_ [[index|Indices]])
Remove a light from the manager. **[[The index is 0-based!|Notes#indices]]** Returns a reference to the removed light.

### <a name="removeLight"></a>_bool_ removeLight(_[[Light]]&_)
Remove an light. [[Returns false on failure|Notes#errorHandling]].

### <a name="getLights"></a>_{[[Light]]}&_ getLights()
Get an array of all lights.

### <a name="setPhysicsTimePerStep"></a>setPhysicsTimePerStep(_float_ time)
Set the number of seconds elapsed per frame. Useful for slow motion or speeding up everything. **Only affects physics!**

### <a name="getPhysicsTimePerStep"></a>_float_ getPhysicsTimePerStep()
Get the number of seconds elapsing per frame in the physics engine.