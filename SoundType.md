SDL3D supports two sound types. Specify one when [[adding a sound in the resource manager|ResourceManager#addSound]].

# _[[Module|Class vs Module]]_ SoundType
* [Music](#music)
* [Chunk](#chunk)

### <a name="music"></a>Music
Use this type for long sounds. Keep in mind that **only one** music can play at a time.

### <a name="chunk"></a>Chunk
A short sound, useful for sound effects. You can play many chunks at a time.