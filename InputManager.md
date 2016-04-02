This class deals with keyboard input. You get the game's input manager by calling [[getInputManager()|Game#getInputManager]].

Currently, it only supports polling, so keep this in mind. Check out [[KeyCode]] for all key codes you can register.

# _[[Class|Class vs Module]]_ InputManager
* [registerKey](#registerKey)
* [registerKeys](#setImregisterKeysutableData)
* [isKeyPressed](#isKeyPressed)

### <a name="registerKey"></a>registerKey(_[[KeyCode]]_ keyCode)
Register a key. SDL3D will now keep track of its state, and you can easily check if it is being pressed with [isKeyPressed()](#isKeyPressed).

### <a name="registerKeys"></a>registerKey(_[[KeyCode]]_ keyCode)
Register keys. Same as [registerKey()](#registerKey), but with multiple keys, useful to avoid having to call _registerKey()_ a bunch of times.

### <a name="isKeyPressed"></a>isKeyPressed(_[[KeyCode]]_ keyCode)
Check if key is currently pressed. Normally you would call this each step in [[gameStep()|Callbacks#gameStep]].