You can control the mixer and soundboard of Soundscape through `game.soundscape`. Below you can find the mose useful commands:

# Window
The soundscape window can be opened and closed and is accessed through `game.soundscape.mixerApp`

**render**<br>
_render(true)_<br>
Open/render the window: `game.soundscape.mixerApp.render(true)`

**close**<br>
_close()_<br>
Close the window: `game.soundscape.mixerApp.close()`

# Mixer
The mixer is the basis of Soundscape and is used to start, stop and open soundscapes and channels. It is accessed through `game.soundscape`

**start**<br>
_start(channel = undefined)_<br>
Start either the whole soundscape: `game.soundscape.start()`<br>
Or a specific (0-based) channel: `game.soundscape.start(1)`<br>

**stop**<br>
_stop(channel = undefined)_<br>
Stop either the whole soundscape: `game.soundscape.stop()`<br>
Or a specific (0-based) channel: `game.soundscape.stop(1)`<br>

**setSoundscape**<br>
_setSoundscape(newSoundscape, forceStart = false)_<br>
Change to a different soundscape.<br>
You can either use the 0-based soundscape number: `game.soundscape.setSoundscape(0)`<br>
Or the name of the soundscape: `game.soundscape.setSoundscape('Forest')`<br>
If Soundscape is already playing, it will start playing the new soundscape. If it is not playing, it will only load the new soundscape. By setting `forceStart` to true, it will always start playing the soundscape: `game.soundscape.setSoundscape('Forest', true)`

# Mixer Channels
You can control each individual channel from `game.soundscape.channels[n]`, where n is the 0-based channel number.<br>
The master channel is identical to the normal channels but is accessed from `game.soundscape.master`.

**setVolume**<br>
_setVolume(newVolume)_<br>
Sets the volume of the channel (0 to 1.25): `game.soundscape.channels[0].setVolume(0.5)`

**setPan**<br>
_setPan(newPan)_<br>
Sets the pan of the channel (-1 to 1): `game.soundscape.channels[0].setPan(-0.25)`

**setMute**<br>
_setMute(enable)_<br>
Mutes or unmutes the channel (true/false): `game.soundscape.channels[0].setMute(true)`

**setSolo**<br>
_setSolo(enable)_<br>
Solos or unsolos the channel (true/false): `game.soundscape.channels[0].setSolo(true)`

**setLink**<br>
_setLink(enable)_<br>
Links or unlinks the channel (true/false): `game.soundscape.channels[0].setLink(true)`

# Soundboard
The soundboard can be accessed from `game.soundscape.soundboard`

**playSound**<br>
_playSound(soundNr)_<br>
Play a sound from the soundboard. The soundNr is 0-based and starts at the top left of the soundboard: `game.soundscape.soundboard.playSound(0)`

**stopAll**<br>
_stopAll()_<br>
Stop all soundboard sounds: `game.soundscape.soundboard.stopAll()`

**setVolume**<br>
_setVolume(newVolume)_<br>
Set the soundboard volume (0 to 1): `game.soundscape.soundboard.setVolume(0.5)`