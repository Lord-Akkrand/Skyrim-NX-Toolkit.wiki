# **How do I get CFW on my Switch?**

- _Follow [this](https://switch.homebrew.guide/) guide._


# **Does this work with a physical copy?**

- _Yes, this works with both physical and digital._


# **Do SKSE mods work?**

- _No and they never will._


# **Does MCM work?**

- _No, that requires SKSE._


# **Does someone have X mod ported they can share?**

- _No mods are to be shared unless the original author has given permission to upload on [Nexus!](https://www.nexusmods.com/skyrimnintendoswitch)_


# **How do I fix the infinite load screen issue?**

- _Make sure to disable auto save when fast traveling in your game settings._
- _Locate your Skyrim.ini and change fPostLoadUpdateTimeMS=500.0 to fPostLoadUpdateTimeMS=2000.0._
- _Overclocking your Switch can help with this issue. Download [SysClk](https://github.com/retronx-team/sys-clk/releases) and [SysClkEditor](https://github.com/SunTheCourier/sys-clk-Editor/releases)_
- _You might have to many plugins merged together (.esm, .esp, .esl). I recommend not to merge mods that have a lot of content such as, Bruma, Legacy of the Dragonborn, etc._

# **How do I change the default texture size? (2K, 1K, 512).**

- _The toolkit will resize your textures based on what you specify. Open settings.ini and change `defaultsizelimit` to `1048576` for 1K (default), `4194304` for 2K and `262144` for 512._

# **The toolkit said a texture failed to convert, how do I fix this?**

**_Example:_**

`Error During Conversion of d:\programs\skyrimmodding\skyrim-nx-toolkit-master\mrrobot_convertedandpacked\textures\billyro\soulgemstand\soulgemstand_m.dds`

- _Please locate the file in error and let us know in the #help section._

# **What is the difference between the Clobber option and the Clean version in zMerge?**

- _(From Mator) Clobber works by copying records as overrides, "Clobbering" the plugins that were merged off of the merge's masters, and then allowing xEdit to "clamp" the formIDs and references to the new FormID ordinal, just happens to cause everything to line up. Clean works by copying records as new records and then fixing every reference in the merge to point to the new versions of the records in the merge instead of the plugins that were merged, then using xEdit's CleanMasters function to remove the masters._


# **Relink Scripts says it can't find map.json at the top of the log, how do I fix it?**

**_Example:_**

`[WARN] Form ID map for KhajiitHasWarez not found at D:\Programs\Skyrim-NX-Toolkit-master\zMerge\KhajiitHasWarez\merge\map.json`

- _There is a bug that can potentially break the path of your merge output, if this happens it will mess up script relinker because it cant find map.json. Set your merge output to point to your zMerge directory by going to zMerge>Settings>Merge Settings._

# **What is the difference between the the py_ versions of the scripts and the non py_ versions.**

- _The `py_` versions can be more up to date, however it requires [Python 3.X](https://www.python.org/downloads/) since it hasn't been packaged into an exe using PyInstaller. The `py_` version also lets you make edits to certain aspects of the scripts._


# **What edits can be done with the py_ version?**

- _For example, you can edit sizes.py to add rules for texture resizing. If you want a certain path to be 2K, you can set a rule._


# **How do I use the py_ version?**

- _Simply look at the scripts, instead of using convert_mod for example you can use py_convert_mod._


# **How can I speed up the conversion process?**

- _Inside the root of your toolkit you will find `setting.ini`, you can open this and change the thread count to speed up the process up. 1 thread=how many files are being converted at once. Be careful with setting high thread counts, it can cause issues!_

- _You can also turn on multiprcoessing by setting `multiprocessing = False` to `multiprocessing = True`. If you don't have a powerful processor or if you use VM I'd keep this option off._


# **When converting mods, can I mix and match converted mods and non converted?**

- _Yes, the toolkit will skip files that are already converted._


# **The toolkit said a file could not be found, why?**

**_Example:_**

`Found 0 dds files to convert`

`Found 0 32-bit hkx files to convert`

`Found 0 64-bit hkx files to convert`

`Found 0 txt files to convert`

`Found 0 sound files to convert`

- _Remove any spaces or symbols on the mod folder name. Do NOT change anything inside that folder. Your directory should be `MODNAME>(MOD FILES INSIDE)` NOT MOD NAME>(MOD FILES INSIDE)._

# **Why am I getting "Could not apply rule for" error?** 

- _The most common reason is because you created a mod folder and kept the "Data" folder. Take the contents out of the Data folder and delete the Data folder. Please notify us in the #help section if any other rules don't apply._


# **How do I fix MSVCR100.dll error?**

- _Download [this.](https://www.microsoft.com/en-gb/download/details.aspx?id=8328)_


# **I can't find the Creation Kit to extract `HavocBehaviourPostProcess.exe` for my animations! Can you just add it to the toolkit?**

- _No due to copyright reasons, the Creation Kit can be found inside of [Bethesda Launcher.](https://bethesda.net/game/bethesda-launcher)_


# **I have a 64 bit animation that failed to convert, how do I fix this?**

- _The toolkit can't handle 64 bit behavior animations or skeletons. Source out the same mod from Oldrim (Skyrim Legendary Edition), replace the 64 bit animation with the Oldrim animation._


# **Do I need Skyrim SE to merge plugins? (.esp, .esm).**

- _In order to use zMerge you need to own Skyrim SE on PC._


# **Why is the toolkit marking .esp directory's to be deleted?!**

- _This is part of the cleanup process to reduce unnecessary space. **It is crucial to include the .esp and .esm files with your mods before converting! If you don't it will delete files you need.**_

