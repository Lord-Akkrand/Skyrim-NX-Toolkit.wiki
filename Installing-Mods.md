
**1: Setup:**

- Download the LayeredFS/.ini structure [here](https://github.com/Doodlezoid/Skyrim-NX-Setup), extract and copy **atmosphere** to the root of your SD Card. The file structure should look like this: `SD:/atmosphere/titles/01000A10041EA000/romfs` will contain your .ini files and `SD:/atmosphere/titles/01000A10041EA000/romfs/Data` will contain your .esp and .bsa files

- Once you've download your mods drag and drop your .esp and .bsa files into `SD:/atmosphere/titles/01000A10041EA000/romfs/Data`

The Data folder is case-sensitive. It MUST be capital D "Data", NOT "data"

If using ReiNX or SXOS, rename the "Atmosphere" folder to ReiNX or SXOS respectively. **We won't offer any further support for either of these CFWs**:

- Atmosphere is currently the only CFW that natively implements protections against crashes. It has a module that, instead of saving any crash reports to the system, which will be sent to Nintendo, even with that option disabled in your Settings, it dumps them to the SD, where Nintendo never knows it even crashed. 

- ReiNX on the other hand, does not have this. As well as their decision to not have everything drag and drop ready, it requires extra steps just to enable LayeredFS, this is from Rei himself. 

- SXOS is just a mix up of random Atmosphere/ReiNX code, with a bunch of homebrew projects, taken, closed sourced, and sold to you, which is illegal and license breaking, which is also why they chose to use China as their "home" because China doesn't care about that, sadly.

**2: Configuring Skyrim.ini and Skyrim_XX.ini:**

- Navigate to `D:/atmosphere/titles/01000A10041EA000/romfs/` and open `skyrim.ini` and `skyrim_xx.ini` "xx" representing the language you use in game. For example, I have my language set to English so I will use skyrim_en.ini.

- Inside of `skyrim.ini` you will add each .esp into lines `sTestFile1` through `sTestFile10`.

**Example:**

![skyrim.ini](https://i.imgur.com/6kpbCSb.png)

- Inside of `skyrim.ini` you will also add your `- Meshes.bsa, - Sounds.bsa, - Scripts.bsa, - Misc.bsa, - Animations.bsa` to line `sResourceArchiveList`. Make sure to add `.bsa` extension followed by a `,` to separate every `.bsa` file. The last `.bsa` should not have a `,`.

**You must also add your `- Animations.bsa` to `sArchiveToLoadInMemoryList`!**

**Example:**

![skyrim.ini](https://i.imgur.com/LEzAOXp.png)
[Can't see? Click here.](https://i.imgur.com/LEzAOXp.png)

- Inside of `skyrim_xx.ini` you will add all `- Textures.bsa, - Voices.bsa` into line `sResourceArchiveList2` and replicate what you did above.

**LOAD UP YOUR GAME AND PLAY!**