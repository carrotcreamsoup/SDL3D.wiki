A GPUBuffer is a chunk of memory stored on your graphics card. [[ObjectGeometries|ObjectGeometry]] makes big use of them.

This buffer holds [[Vec3s|Vec3]].

# _[[Class|Class vs Module]]_ GPUBuffer_vec3
* [setMutableData](#setMutableData)
* [setImmutableData](#setImmutableData)
* [read](#read)
* [modify](#modify)

### <a name="setMutableData"></a>setMutableData(_\{[[Vec3]]\}_ data)
Set the buffer's data as mutable. This replaces all of the current data. This data can be modified.

### <a name="setImmutableData"></a>setImmutableData(_\{[[Vec3]]\}_ data)
Set the buffer's data as immutable. This replaces all of the current data. This data cannot be modified.

### <a name="read"></a>_\{[[Vec3]]\}_ read()
Read the buffer's data. Beware! This copies the data, so it can be quite heavy.

### <a name="modify"></a>modify(_int_ offset, _\{[[Vec3]]\}_ data)
Replace the buffer's data at the offset with new data. Only works if the data is immutable, see [setMutableData()](#setMutableData).