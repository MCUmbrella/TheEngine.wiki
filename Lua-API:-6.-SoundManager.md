# SoundManager

## Static functions

### addSound
Register a sound effect to the sound manager.

Parameter:
- **String name**: The friendly name of the sound.
- **String path**: The relative path of the sound file, starts from "(user project folder)/assets/sounds/".

Return: A Sound object.

Throw:
- **EngineException** when:
  - the sound with this name already exists

**CAUTION:** If the file cannot be read for some reason, the sound effect will still be registered, but there will be no sound when using it.

Example:
```lua
--[[
  Assume you have a project called "MyGame", and a file is located in:
  "MyGame/assets/sounds/sfx/misc/test.flac",
  the following code loads it into the sound manager for further use.
]]--
SoundManager.addSound("testSound", "sfx/misc/test.flac")
```

### removeSound
Remove a registered sound effect.

Parameter:
- **String name**: The friendly name of the sound.

Throw:
- **EngineException** when:
  - the sound with this name doesn't exists

```lua
-- Remove the sound loaded before
SoundManager.removeSound("testSound")
```

### getSound
Get a loaded sound effect by name.

Parameter:
- **String name**: The friendly name of the sound.

Return: The Sound object with the specified name.

Throw:
- **EngineException** when:
  - the sound with this name doesn't exists

Example:
```lua
test_sound = SoundManager.getSound("testSound")
```

### hasSound
Check if a sound with the specified name exists.

Parameter:
- **String name**: The friendly name of the sound.

Return: true if so, false otherwise.

Example:
```lua
if SoundManager.hasSound("testSound")
then
  Runtime.log("Sound exists")
else
  Runtime.log("Sound doesn't exist")
end
```

***

### addMusic
Register a music to the sound manager.

Parameter:
- **String name**: The friendly name of the music.
- **String path**: The relative path of the music file, starts from "(user project folder)/assets/sounds/".

Return: A Music object.

Throw:
- **EngineException** when:
  - the music with this name already exists

**CAUTION:** If the file cannot be read for some reason, the music will still be registered, but there will be no sound when using it.

### removeMusic
Remove a registered music.

Parameter:
- **String name**: The friendly name of the music.

Throw:
- **EngineException** when:
  - the music with this name doesn't exists

### getMusic
Get a loaded music by name.

Parameter:
- **String name**: The friendly name of the music.

Return: The Music object with the specified name.

Throw:
- **EngineException** when:
  - the music with this name doesn't exists

### hasMusic
Check if a music with the specified name exists.

Parameter:
- **String name**: The friendly name of the music.

Return: true if so, false otherwise.

***

### gc
Unload unused sound and music from memory.

Files previously loaded using `addSound()` and `addMusic()` are retained in memory for reuse. Unless a file's usage count is 0 (no Music or Sound with the path to its location) and the user calls `gc()`, it will not be automatically unloaded.

Example:
```
function cleanup()
  SoundManager.removeSound("testSound")
  SoundManager.gc()
end
```