This tool can be used to edit `trscn` files from Pokemon Scarlet and Pokemon Violet.

For this it can operate in 3 different modes (`Single File`, `Folder`, `RomFS`).

### Single File
This mode allows the editing of single files, directly picked via FilePicker.

Any changes made can be saved via the `File -> Save Scene Object`.

### Folder
Selecting a Folder will show a separate dialog with all `trscn` Files in that Folder and all SubFolders.\
Selecting a File in that dialog allows to open it.

Two additional Options are available:
* `Load Subscenes?` - automatically load SubScenes in the same Editor Window
* `convert Rotation to Deg?` - convert the Rotation to Degree in the Object preview\
![image](https://github.com/user-attachments/assets/aa2d6f2d-b5b4-4246-831a-22bcfeed78ce)

### RomFS
This mode loads all `trscn` files from a full RomFS Dump of the game.\
That Dump should at a minimum contain the `arc` folder and within it the original `data.trpfd` and `data.trpfs` files.

This mode needs a `GFPAKHashCache.bin` with all the hashes of the game files.\
This file uses the the same format as SwitchToolbox and can be automatically generated from the known hash list from the PokeDocs Github.

Secondly a copy of the `oo2core_6_win64.dll` also often known as "Oodle dll".

If both are present a list of all known `trscn` files in the RomFS Dump will be shown same as in `Folder` mode.