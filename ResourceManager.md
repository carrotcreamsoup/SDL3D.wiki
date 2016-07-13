This class contains and keeps track of all resources (objects, textures, shaders, etc). You can get the game's resource manager with [[getResourcemanager()|Game#getResourceManager]].

# _[[Class|Class vs Module]]_ ResourceManager
* [addShader](#addShader)
* [addNamedShader](#addNamedShader)
* [findShader](#findShader)
* [clearShaders](#clearShaders)
* [addTexture](#addTexture)
* [addNamedTexture](#addNamedTexture)
* [findTexture](#findTexture)
* [clearTextures](#clearTextures)
* [addObjectGeometryGroup](#addObjectGeometryGroup)
* [addNamedObjectGeometryGroup](#addNamedObjectGeometryGroup)
* [addCustomObjectGeometryGroup](#addCustomObjectGeometryGroup)
* [findObjectGeometryGroup](#findObjectGeometryGroup)
* [clearObjectGeometryGroups](#clearObjectGeometryGroups)
* [addSound](#addSound)
* [addNamedSound](#addNamedSound)
* [findSound](#findSound)
* [clearSounds](#clearSounds)

### <a name="addShader"></a>_[[Shader]]&_ addShader(_string_ vertexShaderFile, _string_ fragmentShaderFile)
Add (and process) a [[Shader]] program. The files are in the shaders directory. The name shader name is automatically generated from the file names. Returns the newly create shader.

---

### <a name="addNamedShader"></a>_[[Shader]]&_ addNamedShader(_string_ name, _string_ vertexShaderFile, _string_ fragmentShaderFile)
Add a [[Shader]], but specify the name to find them later. Same as _addShader()_. Returns the newly created shader.

---

### <a name="findShader"></a>_[[Shader]]&_ findShader(_string_ shaderName)
Find the shader by name.

---

### <a name="clearShaders"></a>clearShaders()
Clear all [[Shaders|Shader]] from memory.

---

### <a name="addTexture"></a>_[[Texture]]&_ addTexture(_string_ textureFile, _[[TextureType]]_ type)
Add a [[Shader]] and store it on the GPU. See [[TextureType]] for information on types. Generates name from file name. Returns the newly create texture.

---

### <a name="addNamedTexture"></a>_[[Texture]]&_ addNamedTexture(_string_ textureName, _string_ textureFile)
Same as _addTexture()_, but with a name instead of an automatically generated one. Returns the newly created texture.

---

### <a name="findTexture"></a>_[[Texture]]&_ findTexture(_string_ textureName)
Find the texture by name.

---

### <a name="clearTextures"></a>clearTextures()
Clear all [[Textures|Texture]], great for freeing vram!

---

### <a name="addObjectGeometryGroup"></a>_[[ObjectGeometryGroup]]&_ addObjectGeometryGroup(_string_ objectFile)
Add an [[ObjectGeometryGroup]] and store it on the GPU. This would be a _.obj_ file containing one or more objects. Generates a name from the file name. Returns the newly create object geometry group. Objects in the object file that have the same name will be modified to have unique names.

---

### <a name="addNamedObjectGeometryGroup"></a>_[[ObjectGeometryGroup]]&_ addNamedObjectGeometryGroup(_string_ objectGeometryGroupName, _string_ objectFile)
Add an [[ObjectGeometryGroup]] and specify a name instead of automatically generating one from the file name. Returns the newly create object geometry group.

---

### <a name="addCustomObjectGeometryGroup"></a>_[[ObjectGeometryGroup]]&_ addCustomObjectGeometryGroup(_[[ObjectGeometryGroup]]&_ customGroupToTrack)
Add an [[ObjectGeometryGroup]] that was created from Lua. The only use to this function is to let the resource manager track the object geometry group for us so we can get it back using [findObjectGeometryGroup](#findObjectGeometryGroup).

---

### <a name="findObjectGeometryGroup"></a>_[[ObjectGeometryGroup]]&_ findObjectGeometryGroup(_string_ shaderName)
Find the [[ObjectGeometryGroup]] by name.

---

### <a name="clearObjectGeometryGroups"></a>clearObjectGeometryGroups()
Clear all [[ObjectGeometryGroups|ObjectGeometryGroup]] from memory.

---

### <a name="addSound"></a>_[[Sound]]&_ addSound(_string_ soundFile, _[[SoundType]]_ soundType)
Add a new [[Sound]]. See [[SoundType]] for more information on each type. The sound's name is generated from the file name.

---

### <a name="addNamedSound"></a>_[[Sound]]&_ addNamedSound(_string_ soundName, _string_ soundFile, _[[SoundType]]_ soundType)
Add a new [[Sound]] with the specified name.

---

### <a name="findSound"></a>_[[Sound]]&_ findSound(_string_ soundName)
Find the [[Sound]] by name.

---

### <a name="clearSounds"></a>clearSounds()
Clear the [[Sounds|Sound]] from memory.