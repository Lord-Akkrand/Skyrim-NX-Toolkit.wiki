Skyrim NX Toolkit requires Windows.

[Official Releases](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit/releases) of the Skyrim NX Toolkit require [Microsoft Visual C++ 2010 SP1 Redistributable Package (x86)](https://www.microsoft.com/en-gb/download/details.aspx?id=8328) and [Microsoft Visual C++ Redistributable 2019](https://aka.ms/vs/16/release/VC_redist.x64.exe).

The [repo](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit) can be more up-to-date, however it requires [Python 3.x](https://www.python.org/downloads/) since it hasn't been packaged into an exe using PyInstaller. It's bleeding edge, so therefore **may have issues**.

There are further external tools that the toolkit will attempt to download if you don't have them in the `Utilities` directory, or that you must source yourself.
These tools are:
- `nvddsinfo.exe` <https://github.com/castano/nvidia-texture-tools/releases>
- `textconv.exe` <https://github.com/microsoft/DirectXTex/releases/tag/feb2019>
- `texdiag.exe` <https://github.com/microsoft/DirectXTex/releases/tag/feb2019>
- `HavocBehaviourPostProcess.exe` is available from the Bethesda Creation Kit.  
**This is necessary to convert any mod that has animations in it. If you have the CK, you need to copy `Tools\HavokBehaviorPostProcess\HavocBehaviourPostProcess.exe` to the `Utilities` directory in the Skyrim-NX-Toolkit.**

