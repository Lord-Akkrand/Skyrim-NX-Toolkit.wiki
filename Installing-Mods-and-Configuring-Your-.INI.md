**1: Installing Mods:**

- Download the LayeredFS/.ini structure [here](https://github.com/Doodlezoid/Skyrim-NX-Setup), extract and copy **atmosphere** to the root of your SD Card. The file structure should look like this: `SD:/atmosphere/titles/01000A10041EA000/romfs` will contain your .ini files and `SD:/atmosphere/titles/01000A10041EA000/romfs/Data` will contain your .esp and .bsa files.

- Once you've download your mods drag and drop your .esm/.esp and your **converted** mods (.bsa) files into `SD:/atmosphere/titles/01000A10041EA000/romfs/Data`. **The Data folder is case-sensitive. It MUST be capital D "Data", NOT "data."**

If using ReiNX or SXOS, rename the "Atmosphere" folder to ReiNX or SXOS respectively. **We only offer support for Atmosphere.**

**2: Configuring Skyrim.ini and Skyrim_xx.ini manually:**

Below are the steps to manually configure your .ini files, you can manually do it or utilize **[Load Order](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit/wiki/Load-Order)** to do it for you.

- Navigate to `D:/atmosphere/titles/01000A10041EA000/romfs/` and open `skyrim.ini` and `skyrim_xx.ini` "xx" representing the language you use in game. For example, I have my language set to English so I will use skyrim_en.ini.

- Inside of `skyrim.ini` you will add each .esm or .esp into lines `sTestFile1` through `sTestFile10`.

- Inside of `skyrim.ini` you will also add your base .bsa to `sResourceArchiveList`, this .bsa does not have a `-` after its name. You will also add `- Meshes.bsa, and - Animations.bsa` to line `sResourceArchiveList`. **You must also add your `- Animations.bsa` to `sArchiveToLoadInMemoryList`!** 

Make sure to add `.bsa` extension followed by a `,` to separate every `.bsa` file. The last `.bsa` should not have a `,`.

**[Example of Skyrim.ini](https://pastebin.com/c3Cm0L9m).**

- Inside of `skyrim_xx.ini` you will add all `- Textures.bsa, - Voices.bsa` into line `sResourceArchiveList2` and replicate what you did above.

**[Example of Skyrim_en.ini](https://pastebin.com/geuXuBJM).**