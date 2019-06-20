Skyrim NX Toolkit requires Windows

[Official Releases](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit/releases) of the Skyrim NX Toolkit require [Microsoft Visual C++ 2010 SP1 Redistributable Package (x86)](https://www.microsoft.com/en-gb/download/details.aspx?id=8328)

The [repo](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit) can be more up-to-date, however it requires [Python 3.x](https://www.python.org/downloads/) since it hasn't been packaged into an exe using PyInstaller. It's bleeding edge, so therefore **may have issues**

There are further external tools that the toolkit will attempt to download if you don't have them in the `Utilities` directory, or that you must source yourself.
These tools are:
- `nvddsinfo.exe` <https://github.com/castano/nvidia-texture-tools/releases>
- `textconv.exe` <https://github.com/Microsoft/DirectXTex/releases>
- `texdiag.exe` <https://github.com/Microsoft/DirectXTex/releases>
- `HavocBehaviourPostProcess.exe` is available from the Bethesda Creation Kit.  
**It is necessary to convert any mod that has animations in it, and you are also required to have a 32-bit version of those animation files in order to perform that conversion. If you have the CK, you need to copy `Tools\HavokBehaviorPostProcessHavocBehaviourPostProcess.exe` to the `Utilities` directory in the Skyrim-NX-Toolkit.**

**How to convert mods:**

- Make a new folder inside your toolkit, name it whatever you want WITHOUT any spaces. Example: `HereIsMyMod`.

- Drag and drop the mod you want to convert into `HereIsMyMod`. (.BSA, .ESM, .ESP, Textures, Meshes, Scripts, Sounds, Interface, Music, Seq, etc.) **Do not rename any mod files or any .esp files inside of `HereIsMyMod`.**

- Open up command prompt, type `CD` to change directory to the toolkit. Example: `CD C:\Users\Michael\Desktop\Toolkit`.

- Then type convert_mod and enter the name of the folder you want to convert. Example: `convert_mod ThisIsMyMod`.

- This will create a new folder inside your toolkit with all the converted files, the new folder will be called `ThisIsmyMod_ConvertedAndPacked`.

You're done converting your PC mod to Switch format.

[Here's a video on the process.](https://youtu.be/HvsfitB6wGM)

