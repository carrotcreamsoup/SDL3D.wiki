SDL3D supports multiple texture types. Specify a type when [[adding a texture in the resource manager|ResourceManager#addTexture]].

# _[[Module|Class vs Module]]_ TextureType
* [BMP](#bmp)
* [DDS](#dds)

### <a name="bmp"></a>BMP
Simple BGR _.bmp_ texture.

### <a name="dds"></a>DDS
A compressed _.dds_ texture. It can either be compressed by DXT1, DXT3 or DXT5. Keep in mind that you HAVE to flip the texture (on the y-axis) before compressing (check out the compress tool in the tools directory).