This class contains everything concerning your game. The only way to get a reference to it is by calling [[getGame|Global#getGame]]

# _[[Class|Class vs Module]]_ Game
* [[quit|Game#quit]]
* [setName](#setName)
* [getName](#getName)
* [setSize](#setSize)
* [getSize](#getSize)
* [setMaxFramesPerSecond](#setMaxFramesPerSecond)
* [setMainWindowPosition](#setMainWindowPosition)
* [getMainWindowPosition](#getMainWindowPosition)
* [reCenterMainWindow](#reCenterMainWindow)
* [setGraphicsBackgroundColor](#setGraphicsBackgroundColor)
* [getGraphicsBackgroundColor](#getGraphicsBackgroundColor)
* [getResourceManager](#getResourceManager)
* [getInputManager](#getInputManager)
* [getEntityManager](#getEntityManager)

### <a name="quit"></a>quit()
Quit the game. No cleanup is required

### <a name="setName"></a>setName(_string_ name)
Set the game's name (this name will be visible on the window's title bar).
The default name of a game is _SDL3D_.

### <a name="getName"></a>_string_ getName()
Get the game's name.

### <a name="setSize"></a>setSize(_[[IVec2]]_ size)
Set the game window's size in pixels. Consider calling [reCenterMainWindow()](#reCenterMainWindow) after calling this.
The default width is 800 and height, 600.

### <a name="getSize"></a>_[[IVec2]]_ getSize()
Get the game's window size.

### <a name="setMaxFramesPerSecond"></a>setMaxFramesPerSecond(_int_ maxFPS)
Set the game's max frames per second. Normally, this is 60. Surpassing 120 can lead to weirdness right now since game movement is based on the fact that the frame rate will not surpass 120. If 120 is not enough, you can easily change it in Game.cpp, but make sure you don't have v-sync!

### <a name="setMainWindowPosition"></a>setMainWindowPosition(_[[IVec2]]_ position)
Set the upper left corner of the game's window based on the screen's upper left corner.

### <a name"getMainWindowPosition"></a>_[[IVec2]]_ getMainWindowPosition()
Get the game's window upper left corner position on the screen.

### <a name="reCenterMainWindow"></a>reCenterMainWindow()
Re-center the game's window. Useful after changing the size.

### <a name="setGaphicsBackgroundColor"></a>setGaphicsBackgroundColor(_[[Vec3]]_ color)
Set the background color (the clear color). Anything will be drawn over this.

### <a name="getGraphicsBackgroundColor"></a>_[[Vec3]]_ getGraphicsBackgroundColor()
Get the background color.

### <a name="getResourceManager"></a>_[[ResourceManager]]&_ getResourceManager()
Get the game's resource manager object.

### <a name="getInputManager"></a>_[[InputManager]]&_ getInputManager()
Get the game's input manager.

### <a name="getEntityManager"></a>_[[EntityManager]]_ getEntityManager()
Get the game's entity manager.
