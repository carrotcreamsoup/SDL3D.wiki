A shader is a program that runs on the graphics card. Right now, the engine uses [OpenGL](https://www.opengl.org/) so it only supports [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language). Each shader program has two files: the vertex shader and the fragment shader. Their specifics can be found [here](https://www.opengl.org/wiki/Shader). Normally, you would not even need to modify the default SDL3D shaders found the shaders directory, all you would normally need to do is to add them.

To add a shader, check out [[ResourceManager's addShader|ResourceManager#addShader]].

# _[[Class|Class vs Module]]_ Shader
* [getName](#getName)

### <a name="getName"></a>_string_ getName()
Get the shader's name.