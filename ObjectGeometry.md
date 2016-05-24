An object geometry holds all the necessary data to create an object (indices, vertex positions, UV coords, normals). This data is stored on the GPU using GPUBuffers (either [[GPUBuffer_uint]], [[GPUBuffer_vec2]] or [[GPUBuffer_vec3]]. You can create an object geometry from Lua, which lets you do some awesome stuff.

# _[[Class|Class vs Module]]_ ObjectGeometry
* _[[Constructor|Understanding the Lua API reference#constructors]]_ [ObjectGeometry](#objectGeometry)
* [getName](#getName)
* [getIndexBuffer](#getIndexBuffer)
* [getPositionBuffer](#getPositionBuffer)
* [getUVBuffer](#getUVBuffer)
* [getNormalBuffer](#getNormalBuffer)

### <a name="objectGeometry"></a>ObjectGeometry(_string_ name, _\{int\}_ indices, _\{[[Vec3]]\}_ positions, _\{[[Vec2]]\}_ UVCoords, _\{[[Vec3]]\}_ normals, 
Create a new geometry. Consider using an [[ObjectGeometryGroup]] for holding your geometries. Then, you can use the [[ResourceManager]] to track them. However, simply using an object geometry by its own is fine.

### <a name="getName"></a>_string_ getName()
Get the object geometry's name.

### <a name="getIndexBuffer"></a>_[[GPUBuffer_uint]]&_ getIndexBuffer()
Get the index buffer. The number of elements in this buffer is equal to the amount of vertices in the mesh. Each value in this buffer holds an index to the other buffers (positions, UVs, normals). If you want to avoid this, just set the index buffer from 0 to n number of vertices, and fill in your other buffers as you wish (in the order of your vertices). **The index buffer has 0-based indices, since this is what OpenGL wants. See _[[indices|Indices]]_.**

### <a name="getPositionBuffer"></a>_[[GPUBuffer_vec3]]&_ getPositionBuffer()
Get the position buffer. This buffer holds all the vertex positions of the meshes. Keep in mind that they are indexed, check out [getIndexBuffer()](#getIndexBuffer).

### <a name="getUVBuffer"></a>_[[GPUBuffer_vec2]]&_ getUVBuffer()
Get the UV buffer. This buffer holds the UV-coords (texcoords) of the mesh. Keep in mind it is indexed, check out [getIndexBuffer()](#getIndexBuffer).

### <a name="getNormalBuffer"></a>_[[GPUBuffer_vec3]]&_ getNormalBuffer()
Get the normal buffer. This buffer holds the normals; the vectors used for lighting effects. Keep in mind it is indexed, check out [getIndexBuffer()](#getIndexBuffer).