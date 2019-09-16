The NX-TOOLKIT team is proud to announce that we've overcome the barrier of being limited to 10 plugins!

# **DISCLAIMER:**
**ENSURE THAT YOUR SKYRIM SE DIRECTORY ON PC IS CLEAN, I SUGGEST TO MAKE A SEPARATE INSTALL OF SKYRIM SE JUST FOR YOUR SWITCH MODDING NEEDS. FAILURE TO DO THIS WILL RESULTS IN OTHER MOD FRAGMENTS, SKSE, SCRIPTS, ETC MESSING UP YOUR LOAD ORDER.**

# **Requirements:**
- [Skyrim SE for PC.](https://store.steampowered.com/app/489830/The_Elder_Scrolls_V_Skyrim_Special_Edition/)

- [SSEEdit](https://www.nexusmods.com/skyrimspecialedition/mods/164).

- [Mod Organizer 2](https://www.nexusmods.com/skyrimspecialedition/mods/6194).

- A blank .esp plugin, you can download it [here](https://www.nexusmods.com/skyrimspecialedition/mods/23658/?tab=files). Make sure to drop an endorsement!

# **Step 1:**

- Now that you have your blank .esp, lets add it to your mods directory so it shows up in MO2. Select "Open Mods folder", make a new folder and drop your .esp in there. Name your folder and .esp something **DIFFERENT** from your your other mods to avoid conflicts!

![](https://i.imgur.com/P96hh7P.png)

# **Step 2:**

- Ensure that all .esl plugins are renamed to .esp. Follow the images below for easy steps.

Select "Open Mods folder".

![](https://i.imgur.com/XAZZKCZ.png)

Now simply search for .esl and rename the file to .esp.

![](https://i.imgur.com/kLIXS4y.png)

- Go back to MO2 and refresh.

![](https://i.imgur.com/0XsxmCn.png)

- **After refreshing make sure to enable your .esp on the right panel!**

# **Step 3:** 

- Locate your Mod Organizer 2 drop down and select edit.

![](https://i.imgur.com/mZ9IWKw.png)

- Select the + sign and locate SSEEdit.exe, select "OK".

![](https://i.imgur.com/9HyWbSo.png)

- Launch SSSEdit and select every plugin, **write down all the items that contain a .esl header** then hit "OK".

![](https://i.imgur.com/BYs90nL.png)

- Now locate every .esp with a .esl header, we are going to change the header to .esp. Click the + sign on "Record Header".

![](https://i.imgur.com/cXOeQfn.png)

- Double click on the header flag and uncheck "ESL", **hit enter**.

![](https://i.imgur.com/7YT88Sl.png)

- Once you've done this for all your .esl flagged headers, hit "CTRL+S" to save and select "OK".

![](https://i.imgur.com/Fcfto7O.png)

- Refresh Mod Organizer 2.

![](https://i.imgur.com/0XsxmCn.png)

# **Step 4:**

- Make sure all of your plugins are enabled, sort all of your plugins and ensure that your **BLANK** .esp is at the very bottom.

![](https://i.imgur.com/p1oec96.png)

- Open up SSEEdit again and enable all of your plugins, select "OK".

![](https://i.imgur.com/VvNAzLv.png)

- Locate your blank .esp and right click it, select "Add Masters".

![](https://i.imgur.com/5jaTmul.png)

- Select every plugin and select "OK".

![](https://i.imgur.com/ORUoyVv.png)

- Right click your blank .esp again and select "Sort Masters".

![](https://i.imgur.com/LklN34Q.png)

- "CTRL+S" to save your edits, hit "OK".

![](https://i.imgur.com/c5rmWbJ.png)

# **Step 5:**

- Locate your Skyrim.ini and add your blank .esp to `sTestFile1`.

![](https://i.imgur.com/55TkyWw.png)

- Use Mod Organizer 2's "Explore Virtual Folder".

![](https://i.imgur.com/nThuDaL.png)

- Select all of your .esm/.esp (**EXCEPT Skyrim.esm, Update.esm, Dawnguard.esm, HearthFires.esm and Dragonborn.esm**), .ini files (to add to Skyrim.ini later) and all your mod assets.

![](https://i.imgur.com/2qJuC74.png)

- Create a new folder in your Skyrim-NX-Toolkit directory (remember, make sure the name doesn't match any mod name).

- Copy all the selected files to your toolkit directory.

![](https://i.imgur.com/6AF55zJ.png)

- Now you can start the conversion process by following [this](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit/wiki/3:-Converting-Mods-With-Skyrim-NX-Toolkit) guide. 

- When your conversion is all complete copy **ALL** your converted files and **EVERY** plugin to your Switch. Follow [this](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit/wiki/4:-Installing-Mods-and-Tweaking-Your-.INI) guide on how to install mods.

# **ENJOY! -NX-TOOLKIT TEAM**






