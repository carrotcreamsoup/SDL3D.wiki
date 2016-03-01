An object geometry holds all the necessary data to create an object (indices, vertex positions, UV coords, normals). This data is stored on the GPU using [[GPUBuffers|GPUBuffer]]. You can create an object geometry from Lua, which lets you do some awesome stuff.

# _[[Class|Class vs Module]]_ ObjectGeometry
* _[[Constructor|Understanding the Lua API reference#constructors]]_ [ObjectGeometry](#objectGeometry)
* [getName](#getName)
* [getIndexBuffer](#getIndexBuffer)
* [getPositionBuffer](#getPositionBuffer)
* [getUVBuffer](#getUVBuffer)
* [getNormalBuffer](#getNormalBuffer)

### <a name="objectGeometry"></a>ObjectGeometry(_string_ name, _\{int\}_ indices, _\{[[Vec3]]\}_ positions, _\{[[Vec2]]\}_ UVCoords, _\{[[Vec3]]\}_ normals, 
Get the texture's name.

### <a name="getName"></a>_string_ getName()
Get the object geometry's name

### <a name="getIndexBuffer"></a>_string_ getIndexBuffer()
Get the index buffer. The number of elements in this buffer is equal to the amount of vertices in the mesh. Each value in this buffer holds an index to the other buffers (positions, UVs, normals). If you want to avoid this 

### <a name="getName"></a>_string_ getName()
Get the texture's name.

### <a name="getName"></a>_string_ getName()
Get the texture's name.

### <a name="getName"></a>_string_ getName()
Get the texture's name.