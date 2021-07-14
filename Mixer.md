<img src="https://github.com/CDeenen/Soundscape/blob/master/img/Mixer.png" align="right" HSPACE="5" width="350">

The mixer is the main screen of Soundscape. You can use it to play and stop soundscapes and soundboard sounds, and mix the various tracks down.<br>
<br>

At the top there are the following buttons and fields, from left to right:
<ul>
   <li><b>Previous Soundscape</b>: Pressing this button will load the previous soundscape</li>
   <li><b>Next Soundscape</b>: Pressing this button will load the next soundscape</li>
   <li><b>Soundscape Name</b>: The name of this soundscape. This can be edited by typing in a new name</li>
   <li><b>Configuration</b>: Opens the <a href="https://github.com/CDeenen/Soundscape/wiki/Configuration-Screen">Configuration</a> screen, where you can add, copy, delete, reorder, import and export soundscapes</li>
   <li><b>Open/Close Soundboard</b>: Pressing this will expand the mixer to include a <a href="https://github.com/CDeenen/Soundscape/wiki/Soundboard">soundboard</a>.</li>
</ul>

The center of the mixer is divided into 9 columns, where the right-most column controls the master volume, and the other columns control a channel. Each channel can play back a single audio track, so in total you can have 8 audio tracks playing.<br>
For each of these channels, there are various buttons and sliders. From the top to the bottom:
<ul>
   <li><b>Sound Configuration</b>: Pressing this button opens the <a href="https://github.com/CDeenen/Soundscape/wiki/Mixer#sound-configuration">sound configuration</a>, where you can select the audio file and set timing options, see below.</li>
   <li><b>Pan</b>: A horizontal slider that can be used to pan the sound to the right or the left. There is a center 'indent', so you can easily find the center. For fine-tuning, the scroll wheel can be used.</li>
   <li><b>Fx</b>: Pressing this buttons opens the <a href="https://github.com/CDeenen/Soundscape/wiki/Effects">effects configuration</a>, where you can configure an equalizer, the playback speed, and a delay.</li>
   <li><b>Mute</b>: Mutes the channel</li>
   <li><b>Solo</b>: Solos the channel (mutes all channels that are not solo'd)</li>
   <li><b>Link</b>: All channels with link enabled, will link their volumes together. So you can move multiple volume sliders at once. Relative volumes are maintained.</li>
   <li><b>Volume</b>: Sets the volume of the sound. You can either drag the slider, or edit the number below it. A volume of 100 means that there is no amplification or attenuation, a volume of 0 means it is silent.</li>
   <li><b>Name</b>: Name of the channel</li>
   <li><b>Start/Stop Channel</b>: Starts or stops the audio for that channel</li>
</ul>

At the bottom there's a big start/stop button, which will start or stop all sounds at the same time.<br>
<br>
Besides setting the sounds to play using the Sound Configuration button, you can also drag and drop playlists or playlist sounds from the sidebar, or using the Sound Importer found in the configuration screen (cog button at the top).<br>
<br>
All the channel volume controls work independently (if 'Link' is not enabled). The volume is relative to the master volume, which is controlled by the right-most slider. So changing the master volume will change the volume of all sounds. The master volume can be set for each soundscape individually. Under the global volume controls (in the sidebar under the 'Audio Playlists' tab) there's a 'Soundscape' slider that will control the volume of everything. It is independent of the channel or master volumes of the soundscapes, and each user can set it to their preference.<br>

<h2>Sound Configuration</h2>
<img src="https://github.com/CDeenen/Soundscape/blob/master/img/SoundConfig.png" align="right" HSPACE="5" width="350">

In this menu you can configure the sound for each channel. You have the following options, some of which are not always visible (depending on what is set at 'Sound Selection'):
<ul>
   <li><b>Name</b>: The name of the channel. This will be displayed at the bottom of the mixer</li>
   <li><b>Sound Selection</b>: Configures how you want to select the sound:
       <ul>
          <li><b>Playlist: Single Sound</b>: Select a single sound from a playlist</li>
          <li><b>Playlist: Complete Playlist</b>: Select a complete playlist. Will play all sounds in the playlist consecutively</li>
          <li><b>Filepicker: Single Sound</b>: Select a single sound using the file picker, wildcard names are allowd to select multiple sounds</li>
           <li><b>Filepicker: Folder</b>: Select a folder. Will play all sounds in the folder consecutively</li>
       </ul>
   </li>
   <li><b>Playlist</b>: (Visible if 'Sound Selection' is set to one of the playlist options) The playlist from which to select a sound</li>
   <li><b>Sound (playlist)</b>: (If 'Sound Selection' is set to 'Playlist: Single Sound') Selects the sound to play from the selected playlist</li>
   <li><b>Sound (filepicker)</b>: (If 'Sound Selection' is set to 'Filepicker: Single Sound') Shows the path to the selected sound. Press the button on the right to open the filepicker</li>
    <li><b>Folder</b>: (Visible if 'Sound Selection' is set to 'Filepicker: Folder') Shows the path to the selected folder. Press the button on the right to open the filepicker</li>
    <li><b>Shuffle</b>: (Visible if 'Sound Selection' is NOT set to 'Playlist: Single Sound') Enabling this will shuffle the sounds in the playlist, folder, or wildcard list</li>
    <li><b>Repeat</b>: Sets whether the sound or selection of sounds should repeat after it is finished playing
  <ul>
  <li><b>Don't Repeat</b>: Don't repeat the sounds</li>
  <li><b>Repeat Single</b>: Repeat a single sound</li>
  <li><b>Repeat All</b>: Will play all sounds in the playlist, folder or wildcard list, and will repeat that</li>
  </ul>
  </li>
  <li><b>Start</b>: The time at which you want to start playback in HH:MM:SS:mm (where 'mm' is millisecons)</li>
   <li><b>Stop</b>: The time at which you want to stop playback in HH:MM:SS:mm (where 'mm' is millisecons)</li>
    <li><b>Duration</b>: The duration of the sound (not editable)</li>
    <li><b>Fade In</b>: The fade in duraction in HH:MM:SS:mm (where 'mm' is millisecons)</li>
    <li><b>Fade Out</b>: The fade out duraction in HH:MM:SS:mm (where 'mm' is millisecons)</li>
  </ul>

<h4>Wildcard Names</h4>
When selecting single sounds using the filepicker, you can use wildcard names so it will randomly play a sound from a selection. To do this, navigate to the folder that contains the sounds, in the textbox append the filename with the common part of the name of the sounds you want to play, followed by an asterisk.
For example, if you have the sounds 'Thunder.wav', 'Thunder2.wav' and 'Thunder3.wav' in the folder 'Assets', you could fill in the following: 'Assets/Thunder*', which will play one of the three sounds randomly when you press the button.