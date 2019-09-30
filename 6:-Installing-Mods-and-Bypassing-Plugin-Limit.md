# **Requirements:**
- [Notepad++](https://notepad-plus-plus.org/downloads/). 
- [Skyrim INIs and Plugin Bypass Patch](https://mega.nz/#!nxc0SITC!FushZzx-wYJTYc_Z7MA_bXaViYOy-hFu9dx2g-1wnvM). Extract this somewhere safe.

# **Moving your converted mods:**

- After extracting `Skyrim INIs and Plugin Bypass Patch` locate `_ConvertedAndPacked` inside of your toolkit. Move all the contents inside that folder to `atmosphere\titles\01000A10041EA000\romfs\Data` (.esp, .esm, .ini, .bsa files).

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

- Name the file `Plugins`**(THIS IS CASE SENSITIVE)** and remove the .txt extension. Select the drop down and select `All types (*.*)`.

![](https://i.imgur.com/4HbK2iZ.png)

- Locate your `Skyrim INIs and Plugin Bypass Patch` folder that you extracted at the beginning of this guide and save `Plugins` to `atmosphere\titles\01000A10041EA000\romfs`.

![](https://i.imgur.com/irbVsAm.png)


# **Configuring your .INIs:**

- Inside of `atmosphere\titles\01000A10041EA000\romfs` you will notice many .INI files. `Skyrim.ini` is where we load 