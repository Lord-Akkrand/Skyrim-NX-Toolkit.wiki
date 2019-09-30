# **Requirements:**
- [Notepad++](https://notepad-plus-plus.org/downloads/). 
- [Skyrim INIs and Plugin Bypass Patch](https://mega.nz/#!nxc0SITC!FushZzx-wYJTYc_Z7MA_bXaViYOy-hFu9dx2g-1wnvM). **(Extract this somewhere safe)**.

# **Moving your converted mods:**

- After extracting `Skyrim INIs and Plugin Bypass Patch` you will have a folder name `atmosphere` with sub folders inside.

- Locate `_ConvertedAndPacked` inside of your toolkit and move all the contents inside `_ConvertedAndPacked` to `atmosphere\titles\01000A10041EA000\romfs\Data` (.ESP, .ESM, .INI, .BSA files).

![](https://i.imgur.com/s7qlxnI.png)

# **Configuring your Plugins file:**

- Ensure that your plugins are enabled and sorted. Utilize the sort button and tweak the load order if you need to.

![](https://i.imgur.com/p1oec96.png)

- Inside of Mod Organizer 2 go to your profile.

![](https://i.imgur.com/gHSUV7V.png)

- Locate plugins.txt and open it up with Notepad++.

![](https://i.imgur.com/vm0FItj.png)

- Go to Edit>EOL> and set it to Unix.

![](https://i.imgur.com/RIdqRIK.png)

- Ensure everything in your plugins.txt is in the order you specified. `*` by the plugin name means its enabled.

![](https://i.imgur.com/G6vYhnC.png)

- Go to File>Save As>.

![](https://i.imgur.com/vqGzPPM.png)

- Name the file `Plugins`**(THIS IS CASE SENSITIVE)** and **remove the .txt extension**. Select the drop down and select `All types (*.*)`.

![](https://i.imgur.com/4HbK2iZ.png)

- Locate your `atmosphere` folder that you extracted at the beginning of this guide and save `Plugins` to `atmosphere\titles\01000A10041EA000\romfs`.

![](https://i.imgur.com/irbVsAm.png)

# **Configuring your .INIs:**

- Inside of `atmosphere\titles\01000A10041EA000\romfs` you will notice many .INI files, this is how the game loads your .BSA assets and other configurations. 

![](https://i.imgur.com/irbVsAm.png)

- `Skyrim.INI` will always be used, only 1 of the other "language" `.INI` will be used. If your game is set to English you will use `Skyrim_en.INI`. If its set to Spanish for example, you will use `Skyrim_es.INI`. 

- For this segment we will assume English, so we will be using `Skyrim.INI` and `Skyrim_en.INI`. Open both files with Notepad++.

![](https://i.imgur.com/NTzeVJa.png)

- Go back to `atmosphere\titles\01000A10041EA000\romfs\Data` right click and sort by `Type`. Locate all your .BSA files.

![](https://i.imgur.com/Q4YpVC9.png)

- Inside of `Skyrim.INI` you are going to ADD your `ModNameExample.BSA (whatever you named your mod), - Meshes.BSA, - Animations.BSA, - Sounds.BSA` into the line called `sResourceArchiveList=`. Make sure to follow the same pattern as the original .BSA. **The last .BSA in this line should not have a `,` also make sure that everything is on ONE line, do not hit enter.**

- **Also add your `- Animations.BSA` to `sArchiveToLoadInMemoryList=`**.

**EXAMPLE 1:** `sResourceArchiveList=Skyrim - Misc.BSA, Skyrim - Shaders.BSA, Skyrim - Interface.BSA, Skyrim - Animations.BSA, Skyrim - Meshes0.BSA, Skyrim - Meshes1.BSA, Skyrim - Sounds.BSA, MrRobot - Animations.BSA, MrRobot - Meshes0.BSA, MrRobot - Meshes1.BSA, MrRobot.BSA`

**EXAMPLE 2:** `sArchiveToLoadInMemoryList=Skyrim - Animations.BSA, MrRobot - Animations.BSA`

- Inside of `Skyrim_en.INI` you are going to ADD your `- Textures, - Voices` to `sResourceArchiveList2=`. **The last .BSA in this line should not have a `,` also make sure that everything is on ONE line, do not hit enter.**

**EXAMPLE:** `sResourceArchiveList2=Skyrim - Voices_en0.BSA, Skyrim - Voices_en1.BSA, Skyrim - Textures0.BSA, Skyrim - Textures1.BSA, Skyrim - Textures2.BSA, Skyrim - Textures3.BSA, Skyrim - Textures4.BSA, Skyrim - Textures5.BSA, MrRobot - Textures0.BSA, MrRobot - Textures1.BSA, MrRobot - Textures2.BSA, MrRobot - Voices.BSA, MrRobot - Textures3.BSA`

# **Moving everything to your Switch:**

- Mount your Switch or your SD card and drag your `Atmosphere` folder that you've been working on to the root of your SD card. You're done!