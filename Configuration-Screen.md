In this screen you can manage your soundscapes and import sounds into the soundboard or mixer. You can access this screen from the mixer, by pressing the cog button at the top. With the two tabs at the top you can choose between 'Soundscape Configuration' and 'Sound Importer'<br>

<h1>Soundscape Configuration</h1>
<img src="https://github.com/CDeenen/Soundscape/blob/master/img/SoundscapeConfig.png" align="right" HSPACE="5" width="350">
You will find a list of all the stored soundscapes.<br>
        Each soundscape has multiple buttons:
        <ul>
            <li><b>Load</b>: This will load the soundscape into the mixer</li>
            <li><b>Move Down</b>: Moves the soundscape one position down</li>
            <li><b>Move Up</b>: Moves the soundscape one position up</li>
            <li><b>Copy Soundboard to Selected</b>: Copies the soundboard from this soundscape to all soundscapes with 'select' ticked</li>
            <li><b>Select</b>: Used to select which soundscapes to target for various actions</li>
        </ul>
        At the bottom you will find the multiple buttons. Whenever 'selected soundscapes' are mentioned, this means that it applies to the soundscapes with 'select' ticked.
        <ul>
            <li><b>Select All</b>: Selects all soundscapes</li>
            <li><b>Deselect All</b>: Deselects all soundscapes</li>
            <li><b>Add Soundscape</b>: Adds a new soundscape to the bottom of the list</li>
            <li><b>Duplicate Selected</b>: Duplicates all selected soundscapes to the bottom of the list</li>
            <li><b>Delete Selected</b>: Deletes the selected soundscapes</li>
            <li><b>Export Selected</b>: Exports the selected soundscapes to a file, see below</li>
            <li><b>Import</b>: Imports soundsboards from a file and adds them to the bottom of the list, see below</li>
        </ul>

<h2>Exporting and Importing Soundscapes</h2>
You can export and import soundscapes, either for backing the up, or for sharing with friends.<br>
Soundscape accepts two data formats: '.soundscape' and '.soundscapeData'.

<h3>.soundscapeData files</h3>
For .soundscapeData files, only metadata is imported or exported, meaning that you need to have the same playlists and audio files in your data folder, when you import them again.<br>
For example, if you export a soundscape that uses sounds from a specific playlist, when you import the soundscape you need to have the exact same playlist and sounds set up in Foundry. For files picked with the file picker, the relative location must be the same. <br>
So if you have a file at location 'Data/Assets/Thunder.mp3', when you import the soundscape, you must have a file named 'Thunder.mp3' in the folder Data/Assets.<br>
This function is great for backing up soundscapes.

<h3>.soundscape files</h3>
.soundscape files also include the audio files (and image files for the soundboard).<br>
When importing a .soundscape file, the files that are to be imported are checked with what is already present in your data folder and playlists. 
Files that already exist will not be imported, while files that do not exist yet will be.<br>
Imported files will be imported to 'Data/soundscape'.<br>
Importing or exporting .soundscape files can take long, depending on the amount of files to import. A window will pop up to indicate the progress.<br>
While sharing .soundscapeData files with anyone is fine, sharing .soundscape files might not be. Since they contain actual audio and image files, copyright applies. <b>Only share .soundscape files containing audio that you are allowed to share!</b>


<h3>Exporting</h3>
<img src="https://github.com/CDeenen/Soundscape/blob/master/img/Export.png" align="right" HSPACE="5" width="350">
To export soundscapes, select one or more soundscapes in the 'Soundscape Configuration' and press the 'Export Selected' button, which opens a new dialog.<br>
In this new dialog, set the desired filename, and select whether you want to only export metadata, or also export the files. Then press the 'Export' button. A .soundscapeData or .soundscape file will be generated, which can then be downloaded. Exporting .soundscape files can take long, depending on the amount of files to import. A window will pop up to indicate the progress.

<BR CLEAR="right" />
<h3>Importing</h3>
<img src="https://github.com/CDeenen/Soundscape/blob/master/img/Export.png" align="right" HSPACE="5" width="350">
To import soundscapes, press the 'Import' button in the 'Soundscape Configuration', which opens a new dialog.<br>
In this dialog, select the file to import by pressing the 'Choose File' button, followed by the 'Import' button.

You can use this screen to export files containing soundscape data.<br>
You can either export only metadata, or also export the audio files, <br>
When the export is done processing, the file will be downloaded to your computer with the filename you've set in the export dialog.<br>
<br>

<h1>Sound Importer</h1>
<img src="https://github.com/CDeenen/Soundscape/blob/master/img/SoundImporter.png" align="right" HSPACE="5" width="350">
The sound importer screen gives an easy way to import sounds into the mixer or soundboard.<br>
<br>
A list is generated of all the playlists in Foundry, and some sound effect content modules if they are installed (<a href="https://foundryvtt.com/packages/soundfxlibrary">SoundFx Library</a>, <a href="https://foundryvtt.com/packages/SoundBoard-BlitzCommunityPack">SoundBoard Pack - Community</a> and <a href="https://foundryvtt.com/packages/SoundBoard-BlitzFreePack">SoundBoard Pack - Blitz Free Pack</a>).<br>
Clicking on a playlist or module name expands it to display the contents of that playlist or module in a folder structure.<br>
When you've reached the deepest level, where the sound names are displayed, you can listen to the sound by pressing the play icon on the right.
Pressing the icon again will stop the sound.<br>
<br>
To import one of the sounds into the soundboard or mixer, simply drag the sound onto the desired mixer channel or soundboard button.<br>
You can also drag the complete playlist. And in the case of the content modules, you can drag complete folders.
Only folders containing sounds will play, it does not play sounds from subfolders.