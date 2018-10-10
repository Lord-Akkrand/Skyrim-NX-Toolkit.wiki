#### Load Order Tutorial

One of the most common problems people run into when first adding mods to their Nintendo Switch, is that there's an error somewhere in their ini files, or they put the wrong bsa files in the wrong ini files, or something along those lines.  

The load_order script takes care of all of that for you.  If you give it a directory containing your converted mods, and a text file telling it which ones to use, it will output the `Data` folder you need to copy to your SD card.  

Let's have an example.  

I've converted (or sourced converted versions of) the following mods for my Switch:
```
Campfire
CheatRoom
EnaiUltimate
LAL
LooseMod
LWBSW
MyIniTweaks
LooseMod
SkyLightUI
``` 
Some of them don't actually require conversion (like `SkyLightUI`), but I keep them all together, in their own directories, under a folder I call `WorkingMods`.  You can call yours whatever you like.  For reference I keep my WorkingMods directory in `C:\Skyrim Switch\`

I have 2 main reasons to load new files onto my Switch
- I'm testing a new mod
- I've tested a mod, it works, and now I want to include it with all the other mods I use daily

So, I have 2 load order files, `Main.txt` and `Test.txt`.  You can have as many of these as you like, and call them whatever you like.  

At the moment my `Main.txt` looks like this:
```
4
MyIniTweaks
Campfire
LWBSW
EnaiUltimate
SkyLightUI
LAL
```

Firstly, this is telling my script that it should start using sTestFile4 (overwriting Hyrule.esm).  You can use 5 if you want to keep Hyrule.esm.  You can even use 1 and it will overwrite Dawnguard/HearthFires/Dragonborn, because they are loaded by the executable directly, there's no need for them in the ini file.  
Following that, it's telling the script the order that the mods should be included.  That means their ESP files (if any) will be inserted into the list in increasing order, their BSA files will be included into their respective lists in the correct order.

My `Test.txt` looks like this:
```
4
MyIniTweaks
LooseMod
CheatRoom
LAL
```
It's also overwriting Hyrule.esm, but only loads a few mods, and usually only those I'm testing, or those that aid testing immensely (like LAL, to start wherever I want, or CheatRoom, to bypass level restrictions to test late-game content)

If I run the command line
```
LOAD_ORDER.BAT "C:\Skyrim Switch\WorkingMods" "C:\Skyrim Switch\BuiltLoadOrder" Main
```
The script will copy all of the esp/bsa, and loose files from the mods listed in Main.txt, and put them in `C:\Skyrim Switch\BuiltLoadOrder\Data`  
It will also generate `Skyrim.ini`, and each language file (`Skyrim_de.ini Skyrim_en.ini Skyrim_es.ini Skyrim_fr.ini Skyrim_it.ini Skyrim_ja.ini Skyrim_ru.ini`) in the folder `C:\Skyrim Switch\BuiltLoadOrder`
It will edit those ini files so that
- the esps are loaded in order in the sTestFile block
- any bsa that ends with `Textures.bsa` will be placed in `sResourceArchiveList2` in the main **and** language ini files.
- the remaining bsas are loaded in order in `sResourceArchiveList`
- any bsa that ends with `Animations.bsa` will also be placed in `sArchiveToLoadInMemoryList`
- any ini files in any mod are read, and the contents placed (or edited) in Skyrim.ini


So, in our example, my `C:\Skyrim Switch\BuiltLoadOrder` directory now looks like this:
```
Skyrim.ini
Skyrim_de.ini
Skyrim_en.ini
Skyrim_es.ini
Skyrim_fr.ini
Skyrim_it.ini
Skyrim_ja.ini
Skyrim_ru.ini
Data\Campfire - Textures.bsa
Data\Campfire.bsa
Data\Campfire.esm
Data\EnaiUltimate - Textures.bsa
Data\EnaiUltimate.bsa
Data\EnaiUltimate.esp
Data\LAL - Textures.bsa
Data\LAL.bsa
Data\LAL.esp
Data\LWBSW - Textures.bsa
Data\LWBSW.bsa
Data\SkyLightUI.bsa
```

Some relevant snippets from my `Skyrim.ini` (for reference):
```
sTestFile1=Dawnguard.esm
sTestFile2=HearthFires.esm
sTestFile3=Dragonborn.esm
sTestFile4=Campfire.esm
sTestFile5=EnaiUltimate.esp
sTestFile6=LAL.esp

...

[Interface]
sPosePlayerRaceSexMenu=
bShowTutorials=0
fSafeZoneXWide=30
fSafeZoneYWide=20
fMinSecondsForLoadFadeIn=2.5
fFadeToBlackFadeSeconds=0.5

...


sResourceArchiveList=Skyrim - Misc.bsa, Skyrim - Shaders.bsa, Skyrim - Interface.bsa, Skyrim - Animations.bsa, Skyrim - Meshes0.bsa, Skyrim - Meshes1.bsa, Skyrim - Sounds.bsa, Campfire.bsa, LWBSW.bsa, EnaiUltimate.bsa, SkyLightUI.bsa, LAL.bsa
```

And from `Skyrim_en.ini`:
```
sResourceArchiveList2=Skyrim - Voices_en0.bsa, Skyrim - Voices_en1.bsa, Skyrim - Textures0.bsa, Skyrim - Textures1.bsa, Skyrim - Textures2.bsa, Skyrim - Textures3.bsa, Campfire - Textures.bsa, LWBSW - Textures.bsa, EnaiUltimate - Textures.bsa, LAL - Textures.bsa
```

That's ready to be copied over to my SD card to run the game!

