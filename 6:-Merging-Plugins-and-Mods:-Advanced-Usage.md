We are limited to 10 plugins (.esm/.esp) in total, in order to get around this we need to merge plugins together. Optionally, you can merge all your mods together for a cleaner experience and load order. **This is for advanced users and it requires a lot of steps! Once you get this pattern down it is very easy to do and helps you stay organized.**

**Prerequisites:**
- [Skyrim SE on PC.](https://store.steampowered.com/app/489830/The_Elder_Scrolls_V_Skyrim_Special_Edition/)
- [Mod Organizer 2.](https://www.nexusmods.com/skyrimspecialedition/mods/6194?) 
- [zEdit by Mator.](https://github.com/z-edit/zedit/releases)

**Grab some coffee, tea or beer, lets get started:**
- Open Mod Organizer 2 and add zEdit to the drop down list.
- Add zEdit to Mod Organizer 2.

![](https://i.imgur.com/zIQeNQf.png)

- Download and enable all the mods you want then navigate to the "archive" section in Mod Organizer 2 to extract all your **mod** .bsa by simply right clicking, selecting extract and placing the extracted files into the **same** directory of that particular mod. After you've extracted all your .bsa files then **delete** all the .bsa files. 

![](https://i.imgur.com/q4rleT8.png)

**To easily get to your installed mods select the folder drop down inside of Mod Organizer 2 and "Open Mods Folder" then delete all .bsa files.**

![](https://i.imgur.com/ZSlNZcB.png)

- After you're done extracting all your .bsa files, restart Mod Organizer 2.
- Now that your .bsa are fully extracted you can start preparing your load order, on the left side of Mod Organizer 2 start to organize your mods and **enable** them in the order that you want them to override one another. For example, I want Skyland to override Noble Skyrim so I put Skyland under Noble Skyrim.

![](https://i.imgur.com/4vKVdkb.png)

- Once you've finished your load order you will see all your .esm and .esp files on the right hand side, select the SORT button to allow LOOT to organize your .esm and .esp files in the best order.

![](https://i.imgur.com/p1oec96.png)

- We are now ready to merge our .esp/.esm plugins together. Open zMerge from your drop down menu and run it. 

![](https://i.imgur.com/y0BR1lw.png)

- Once zMerge is open select the "zMerge" option from the drop down and start session.

![](https://i.imgur.com/vggFe3f.png)

- Navigate to your settings>integration settings> and point zMerge to your Mod Organizer 2 root directory (where ModOrganizer.exe exists) and point zMerge to the location of where your mods are installed within Mod Organizer 2 directory.

![](https://i.imgur.com/ZEvo8BD.png)

- Now go to "merge settings" and ensure that zMerge is point to the same directory as your installed mods. (Same directory as above).

![](https://i.imgur.com/oMmAd3X.png)

- Select "create merge", name your .esm/.esp merge and select the **"clobber"** option on "merge method".

![](https://i.imgur.com/usCKT7r.png)

- Go to the "plugins" tab and select the .esm/.esp/.esl files you want to merge. **I suggest not to merge mods that add new content such as Bruma, Legacy of the Dragonborn, etc. Keep in mind, not all plugins like to be merged such as FNIS, Celtic Music, etc.**

![](https://i.imgur.com/hvi49ff.png)

- Go to your "data" tab and click on "General Assets", **ensure "Copy General Assets" is unchecked** keep all the other options enabled and hit "OK" at the bottom.

![](https://i.imgur.com/HvaHUTX.png)

- Now select "Build Merges" at the bottom to merge all your .esm/.esp into 1 single .esp. Let it run its process. It will generate a new folder with the same name as your merged .esp, locate this folder and keep an eye on it because we will need this soon.

![](https://i.imgur.com/HC5RL4O.png)

- Select "Relink Scripts" at the bottom and let it run it process. It will generate a new folder called **Relinker Output**, this is located in the same directory as your merge above.

![](https://i.imgur.com/qKVhAV7.png)

- Once your merge and script relink is complete, close out of Mod Organizer 2 so your new merge is saved.

- We now need to take the contents from inside "Relinker Output" and drag it into your merged plugin folder. For example, my .esp merge was named TutorialMerge.esp so my merge folder is called TutorialMerge. Take the content **inside** "Relinker Output" and move them **inside** of "TutorialMerge".

- Breathe, your merge is now complete! Lets add the TutorialMerge folder into your Mod Organizer 2 load order. Inside of Mod Organizer 2 click the folder drop down and "Open Mods Folder", drag your Merged folder into this directory.

![](https://i.imgur.com/ZSlNZcB.png)

- Restart Mod Organizer 2.
- At the bottom of your load order you will now see your merged .esp along will all proper fixes. Enable this and keep this at the bottom of your load order so it overrides all necessary files.  

![](https://i.imgur.com/38KzFUU.png)

- Go to your Mod Organizer 2 drop down and select "Explore Virtual Folder" and run it.

![](https://i.imgur.com/nThuDaL.png)

- Once this is open you will see a lot of files, the majority of these files are NOT needed. Select your **merged .esp** along with **interface, meshes, music, scripts, seq, sound and texture folders.** 

![](https://i.imgur.com/ySgsPlL.png)

- Go to Edit on the top and select **"copy to folder"**, copy everything into a new folder, name it whatever you want (ensure this new folder has no spaces in the name).

![](https://i.imgur.com/6AF55zJ.png)

- Locate the folder you created and move it to the inside of NX-Toolkit, it will contain ALL of your mods and .esp merged together!

- You are done! Now use the toolkit to convert everything to Switch format by utilizing convert_mod. If you made it this far then you know what to do but if you're new to this then follow this guide **[here.](https://github.com/Lord-Akkrand/Skyrim-NX-Toolkit/wiki/Skyrim-NX-Toolkit-:-Basic-Usage)**