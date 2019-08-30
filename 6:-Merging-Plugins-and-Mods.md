We are limited to 10 plugins (.esm/.esp) in total, in order to get around this we need to merge plugins together. Optionally, you can merge all your mods together for a cleaner experience and load order. **This is for advanced users and it requires a lot of steps! Once you get this pattern down it is very easy to do and helps you stay organized.**

**BEFORE WE GET STARTED:**
- Ensure your PC Skyrim SE directory is clean with no other mods installed into this directory! This includes SKSE! We don't want other mods to ruin your Switch load order and we definitely don't want SKSE scripts added to your Switch load order.

**Prerequisites:**
- [Skyrim SE on PC.](https://store.steampowered.com/app/489830/The_Elder_Scrolls_V_Skyrim_Special_Edition/)
- [Mod Organizer 2.](https://www.nexusmods.com/skyrimspecialedition/mods/6194?) 
- [zEdit by Mator.](https://github.com/z-edit/zedit/releases)

**Grab some coffee, tea or beer, lets get started:**
- Open Mod Organizer 2 and add zEdit to the drop down list.
- Add zEdit to Mod Organizer 2.

![](https://i.imgur.com/zIQeNQf.png)

- Download and enable all the mods you want then navigate to the "archive" section in Mod Organizer 2 to extract all your **mod** .bsa by simply right clicking, selecting extract and placing the extracted files into the **same** directory of that particular mod. 

![](https://i.imgur.com/q4rleT8.png)

- After you've extracted all your .bsa files then **delete all your MOD** .bsa files. 
**To easily get to your mods select the folder drop down inside of Mod Organizer 2 and "Open Mods Folder" then use the search function and search for ".bsa", delete all of them.**

![](https://i.imgur.com/ZSlNZcB.png)

- After you're done extracting/deleting your mod .bsa files, refresh Mod Organizer 2.

![](https://i.imgur.com/0XsxmCn.png)

- Now that your .bsa are fully extracted and gone you can start preparing your load order, on the left side of Mod Organizer 2 start to organize your mods in the order that you want them to override one another. For example, I want Skyland to override Noble Skyrim so I put Skyland under Noble Skyrim.

![](https://i.imgur.com/4vKVdkb.png)

- Once you've finished your load order you will see all your .esm and .esp files on the right hand side, select the SORT button to allow LOOT to organize your .esm and .esp files in the best order.

![](https://i.imgur.com/p1oec96.png)

- We are now ready to merge our .esp/.esm plugins together. Open zMerge from your drop down menu and run it. 

![](https://i.imgur.com/y0BR1lw.png)

- Once zMerge is open select the "zMerge" option from the drop down and start session.

![](https://i.imgur.com/vggFe3f.png)

- Navigate to your settings>integration settings> and point zMerge to your Mod Organizer 2 root directory (where ModOrganizer.exe exists) and point zMerge to the location of where your mods are installed within Mod Organizer 2 directory.

![](https://i.imgur.com/ZEvo8BD.png)

- Now go to "merge settings" and ensure that zMerge is pointing to the directory of your installed mods within Mod Organizer 2 (Same directory as above).

![](https://i.imgur.com/oMmAd3X.png)

- Select "create merge", name your .esm/.esp merge and select the **"clobber"** option on "merge method".

![](https://i.imgur.com/usCKT7r.png)

- Go to the "plugins" tab and select the .esm/.esp/.esl files you want to merge. Do not merge everything into 1 merge! Create separate merges for different categories. 

- Please take a look at how I break up my merges up, feel free to replicate or come up with your own way. Example: USSEP (not merged), [EnemyOverhauls](https://i.imgur.com/DejD3r5.png), [LandscapesAndTextures](https://i.imgur.com/qxuKnmv.png), [CharactersAndNPCs](https://i.imgur.com/w3pZh2N.png), [GamePlayOverhauls](https://i.imgur.com/pP92cLz.png)

![](https://i.imgur.com/hvi49ff.png)

- Go to your "data" tab and click on "General Assets", **ensure "Copy General Assets" is unchecked** keep all the other options enabled and hit "OK" at the bottom.

![](https://i.imgur.com/HvaHUTX.png)

- Now select "Build Merges" at the bottom to merge all your .esm/.esp into 1 single .esp. Let it run its process.

![](https://i.imgur.com/HC5RL4O.png)

- Select "Relink Scripts" at the bottom and let it run it process.

![](https://i.imgur.com/qKVhAV7.png)

- Once your merge and script relink is complete, close out of zMerge so your new merge is saved.

- Refresh Mod Organizer 2

![](https://i.imgur.com/0XsxmCn.png)

- At the bottom of your load order you will now see your merged .esp content as well as your relinked scripts, enable both of these and keep them at the bottom of you load order. **"Relinker Output" should be at the very bottom.**

![](https://i.imgur.com/M5votoO.png)

- Go to your Mod Organizer 2 drop down and select "Explore Virtual Folder" and run it.

![](https://i.imgur.com/nThuDaL.png)

- Once this is open you will see a lot of files, the majority of these files are **NOT** needed. Select your **merged .esp and the .ini that matches your .esp name** along with **interface, meshes, music, scripts, seq, sound and texture folders.** In some circumstances you will also copy over the **video** folder for mods like [Falskaar.](https://www.nexusmods.com/skyrimspecialedition/mods/2057/?)

![](https://i.imgur.com/ySgsPlL.png)

- Go to Edit on the top and select **"copy to folder"**, navigate to your NX-Toolkit folder and create a new folder. Name your mod merge folder whatever you want (ensure this new folder has no spaces in the name).

![](https://i.imgur.com/6AF55zJ.png)

- You are done! Now use the toolkit to convert everything to Switch format by utilizing convert_mod. If you made it this far then you know what to do but if you're new to this then follow this guide **[here.](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit/wiki/Skyrim-NX-Toolkit-:-Basic-Usage)**