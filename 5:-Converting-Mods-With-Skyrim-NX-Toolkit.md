PC mods can be converted to the Switch utilizing the toolkit, everything can be converted with the exception of some 64 bit animations (Skyrim SE animations). If a Skyrim SE animation does not convert then download the Skyrim Legendary Edition version of the mod, extract the animations and add it to your Skyrim SE mod. **SKSE will never be supported.**

# **DISCLAIMER:**
**ENSURE THAT YOUR SKYRIM SE DIRECTORY ON PC IS CLEAN, I SUGGEST TO MAKE A SEPARATE INSTALL OF SKYRIM SE JUST FOR YOUR SWITCH MODDING NEEDS. FAILURE TO DO THIS WILL RESULTS IN OTHER MOD FRAGMENTS, SKSE, SCRIPTS, ETC MESSING UP YOUR LOAD ORDER.**

# **Step 1, exporting your load order:**

- Use Mod Organizer 2's "Explore Virtual Folder".

![](https://i.imgur.com/nThuDaL.png)

- Select all of your .esm/.esp (**EXCEPT Skyrim.esm, Update.esm, Dawnguard.esm, HearthFires.esm and Dragonborn.esm**), .ini files (to add to Skyrim.ini later) and all your mod assets.

![](https://i.imgur.com/2qJuC74.png)

- Create a new folder in your Skyrim-NX-Toolkit directory (remember, make sure the name doesn't match any mod name).

- Copy all the selected files to your toolkit directory.

![](https://i.imgur.com/6AF55zJ.png)

# **Step 2, converting your mods to Switch format:**

- Open up command prompt, type `CD` to change directory to the toolkit. Example: `CD D\ C:\Users\Michael\Desktop\Toolkit`.

- Then type convert_mod and enter the name of the folder you want to convert. Example: `convert_mod ThisIsMyMod`.

- This will create a new output folder inside your toolkit with all the converted files, the new folder will be called `ThisIsmyMod_ConvertedAndPacked`.

You're done converting your PC mod to Switch format.

**Optional: How to convert FNIS based mods:**
- [YouTube Tutorial](https://www.youtube.com/watch?v=YG-yTRiOGyM) - Converting Flower Girls and Amorous Adventures.

# **We are now complete with this section, the next page will guide you to installing your mods.**