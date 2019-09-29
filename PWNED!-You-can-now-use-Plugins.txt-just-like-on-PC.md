# Introduction

Over the last few days, **Jarl Robot** and myself - **Jarl Zappastuff** - were again looking for better ways to bring Skyrim Switch modding to the next level. I won't get into details on how many frustrated hours we had to put into it but results are outstanding!

# Solution

We created an IPS patch you can simply install under the folder **/atmosphere/exefs_patches/skyrim**.

All the patch does is change where the game looks for the Plugins.txt file. Unfortunately, as a collateral effect, the file must be named _**Plugins**_ instead of _**Plugins.txt**_.

# How-To (we should have a better documentation soon)

1. Download and copy the IPS patch into **sdmc:/atmosphere/exefs_patches/skyrim**;
2. Convert and Pack Mods or download pre-converted Mods as usual;
3. Copy all your Mods' assets files (ESM, ESP, BSA, INI) into **sdmc:/atmosphere/titles/01000A10041EA000/romfs/Data**;
4. Copy your Plugins file into **sdmc:/atmosphere/titles/01000A10041EA000/romfs**;

# Notes on the Plugins file

1. The Plugins file follows the same structure as its equivalent PC SSE Plugins.txt;
2. The Plugins file MUST BE SAVED using Unix format (no carriage return 0x0D folks);
3. Comments start with the # symbol;
4. Mods start with the * symbol;
5. You can disable mods by removing the * symbol at the beginning;

# Sample Plugins file

```
# THIS IS MY SAMPLE PLUGIN AND I'M A COMMENT
*Holidays.esp
*No Vampire Attack in Towns.esp
AnotherMod.esp
# AnotherMod.esp won't load as it doesn't start with a *
*Skyrim Reborn.esp
```






