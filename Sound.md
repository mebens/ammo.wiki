`Sound` is a class that abstracts some of the details of managing sounds, such as sound effects and music. Its main feature is allowing you to play multiple instances of a sound at once without having to manage multiple sound sources.

### Long and Short Sounds

When instantiating the `Sound` class, you can tell it whether or not this sound is "long" or "short." All this really determines what new sources are created from. If a sound is long, a source will be created from the sound's file path. If a sound is short, an instance of [`SoundData`](http://love2d.org/wiki/SoundData) will be created from the sound's file path on initialisation and then used to create sources when needed.

[`SoundData`](http://love2d.org/wiki/SoundData) stores decoded sound data, which isn't cheap to store in memory. However, since it's already decoded, it's faster to create sources from it (at least in theory). This is why it should be used for shorter sounds; short sounds have a lot less data in them, and are usually played a lot more often.

All you really need to know is that you should use short sounds for stuff like sounds effects, and long sounds for stuff like music and background ambience.

## Properties

**data**  
The data that this sound uses to make a new source. If `long` is `false` then this will be an instance of [`SoundData`](http://love2d.org/wiki/SoundData). If not, then this will be a string containing the file path of the sound file. Note that you can't set this.

**defaultPan**  
The default X pan that sources are given when created by this sound. The default is 0.

**defaultVolume**  
The default volume that sources are given when created by this sound. The default is 1.

**file**  
A string containing the file path of the sound file. If `long` is `true`, this will be equal to `data`. Note that you can't set this.

**long**  
If `true`, the sound is "long." If `false`, the sound is "short." Note that you can't set this.

## Methods

**initialize(file, long, volume, pan)**  
Initialises the sound.

`file`: A string denoting the path to the sound file.  
`long`: If `true`, the sound will be "long." If `false`, the sound will be "short."  
`volume`: Sets `defaultVolume` to this.  
`pan`: Sets `defaultPan` pan to this.  

**pause(last)**  
Pauses all current sources, or only last created one if specified.

`last`: If `true`, this will only pause the last created source.

**play(volume, pan)**  
Creates and plays a new source for this sound, which it returns.

`volume`: Will set the source's volume to this instead of `defaultVolume`.  
`pan`: Will set the source's X pan to this instead of `defaultPan`.

**resume(last)**  
Resumes all current sources, or only last created one if specified.

`last`: If `true`, this will only resume the last created source.

**rewind(last)**  
Rewinds all current sources, or only last created one if specified.

`last`: If `true`, this will only rewind the last created source.

**stop(last)**  
Stops all current sources, or only last created one if specified.

`last`: If `true`, this will only stop the last created source.
