Sound is great to enrich a game. This class is a simplified version of [SDL_mixer](https://www.libsdl.org/projects/SDL_mixer/) which lets you play many different types of sound cross-platform. It supports a variety of files, including FLAC, MikModMOD, Ogg Vorbis and SMPEG.

See [[ResourceManager's addSound|ResourceManager#addSound]] for details on how to add a song.
There are a couple of sound types, see [[SoundType]] for more information on them.

Only one music can play at a time!! See [[the music type|SoundType#music]].

# _[[Class|Class vs Module]]_ Sound
* [getName](#getName)
* [play](#play)
* [isPlaying](#isPlaying)
* [halt](#halt)
* [pause](#pause)
* [isPaused](#isPaused)
* [resume](#resume)
* [fadeIn](#fadeIn)
* [fadeOut](#fadeOut)
* [setVolume](#setVolume)
* [getVolume](#getVolume)

### <a name="getName"></a>_string_ getName()
Get the sound's name.

### <a name="play"></a>_bool_ play(_int_ numberOfLoops)
Play the sound. Calling this will start playing the sound from the beginning. Will loop the number of times specified. If _numberOfLoops_ is -1, it will loop forever.

Returns true on success, false otherwise. Keep in mind checking for success is virtually useless from Lua; SDL3D already does this.

### <a name="isPlaying"></a>_bool_ isPlaying()
Check if the sound is playing. Does NOT check if it is paused, only checks if [play()](#play) had been called.

### <a name="halt"></a>_bool_ halt()
Halt the sound. You need to call [play()](#play) to play the sound again. Returns true on success, false otherwise. Keep in mind checking for success is virtually useless from Lua; SDL3D already does this.

### <a name="pause"></a>pause()
Pause the sound. Will not do anything if the sound is [halted](#halt) or has not been [played](#play) yet.

### <a name="isPaused"></a>_bool_ isPaused()
Check if the sound is paused. Does not check if the sound was playing.

### <a name="resume"></a>resume()
Resume the sound from a pause. Will continue playing the sound at the place it was paused.

### <a name="fadeIn"></a>_bool_ fadeIn(_float_ fadeTime, _int_ loops)
Fade-in the sound. This is equivalent to [play()](#play), but with a fade-in effect. The fade time is in seconds. The sound will loop the amount of times specified. If this amount is -1, it will loop forever.

Returns true on success, false otherwise. Keep in mind checking for success is virtually useless from Lua; SDL3D already does this.

### <a name="fadeOut"></a>_bool_ fadeOut(_float_ fadeTime)
Fade-out the sound. This is equivalent to [halt()](#halt), but with a fade-out effect. The fade time is in seconds. If loo

Returns true on success, false otherwise. Keep in mind checking for success is virtually useless from Lua; SDL3D already does this.

### <a name="setVolume"></a>setVolume(_int_ volume)
Set the sound's volume, between 0 and 128.

### <a name="getVolume"></a>_int_ getVolume()
Get the sound's volume, between 0 and 128.
