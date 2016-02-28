This class contains and keeps track of all resources (objects, textures, shaders, etc).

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
* [findObjectGeometryGroup](#findObjectGeometryGroup)
* [clearObjectGeometryGroup](#clearObjectGeometryGroup)
* [addSound](#addSound)
* [addNamedSound](#addNamedSound)
* [findSound](#findSound)
* [clearSounds](#clearSounds)

### <a name="addShader"></a>_[[Shader]]&_ addShader(_string_ vertexShaderFile, _string_ fragmentShaderFile)
Add (and process) a _[[Shader]]_ program. The files are in the shaders directory. The name shader name is automatically generated from the file names. Returns the newly create shader.

### <a name="addNamedShader"></a>_[[Shader]]&_ addNamedShader(_string_ name, _string_ vertexShaderFile, _string_ fragmentShaderFile)
Add a _[[Shader]]_, but specify the name to find them later. Same as _addShader()_. Returns the newly created shader.

### <a name="findShader"></a>_[[Shader]]&_ findShader(_string_ shaderName)
Find the shader by name.

### <a name="clearShaders"></a>clearShaders()
Clears all _[[Shaders|Shader]]_ from memory.

### <a name="addTexture"></a>_[[Shader]]&_ addTexture(_string_ textureFile, _[[TextureType]]_ type)
Add a _[[Shader]]_ and store it on the GPU. See _[[TextureType]]_ for information on types. Generates name from file name. Returns the newly create texture.

### <a name="addNamedTexture"></a>_[[Shader]]&_ addNamedTexture(_string_ textureName, _string_ textureFile)
Same as _addTexture()_, but with a name instead of an automatically generated one. Returns the newly created texture.

### <a name="findTexture"></a>_[[Texture]]&_ findTexture(_string_ textureName)
Find the texture by name.

### <a name="clearTextures"></a>clearTextures()
Clear all _[[Textures|Texture_]], great for freeing vram!

### <a name="addObjectGeometryGroup"></a>_[[ObjectGeometryGroup]]&_ addObjectGeometryGroup(_string_ objectFile)
Add an _[[ObjectGeometryGroup]]_ and store it on the GPU. This would be a _.obj_ file containing one or more objects. Generates a name from the file name. Returns the newly create object geometry group.

### <a name="addNamedObjectGeometryGroup"></a>_[[Shader]]&_ addNamedObjectGeometryGroup(_string_ objectGeometryGroupName, _string_ objectFile)
Add an _[[ObjectGeometry]]_ and specify a name instead of automatically generating one from the file name. Returns the newly create object geometry group.

### <a name="findTheObjectGeometryGroup"></a>_[[ObjectGeometryGroup]]&_ findTheObjectGeometryGroup(_string_ shaderName)
Find the _[[ObjectGeometryGroup]]_ by name.

### <a name="clearObjectGeometryGroups"></a>clearObjectGeometryGroups()
Clear all _[[ObjectGeometryGroups|ObjectGeometryGroup]]_ from memory.

### <a name="addSound"></a>_[[Sound]]&_ addSound(_string_ soundFile, _[[SoundType]]_ soundType)
Add a new _[[Sound]]_. See _[[SoundType]]_ for more information on each type.

### <a name="addNamedSound"></a>_[[Sound]]&_ addNamedSound(_string_ soundName, _string_ soundFile)
Add a new _[[Sound]]_ with the specified name.

### <a name="findSound"></a>_[[Sound]]&_ findSound(_string_ soundName)
Find the _[[Sound]]_ by name.

### <a name="clearSounds"></a>clearSounds()
Clear the _[[Sounds|Sound]]_ from memory.