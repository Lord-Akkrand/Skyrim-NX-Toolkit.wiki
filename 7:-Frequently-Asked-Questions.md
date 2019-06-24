<div class="faqlist">
  <ol>
  <r:children:each>
    <li><a href="#<r:slug />"><r:title /></a></li>
  </r:children:each>
  </ol>
</div>

<r:children:each>
<div class="faqitem">
  <a name="<r:slug />"><h3><r:title /></h3></a>
  <r:content />
</div>
</r:children:each>

**Q:** How do I get CFW on my Switch?

**A:** Follow [this](https://switch.homebrew.guide/) guide.

**Q:** Does this work with a physical copy?

**A:** Yes, this works with both physical and digital.

**Q:** Do SKSE mods work?

**A:** No and they never will.

**Q:** Does MCM work?

**A:** No, that requires SKSE.

**Q:** Does someone have X mod ported they can share?

**A:** No mods are to be shared unless the original author has given permission to upload on [Nexus!](https://www.nexusmods.com/skyrimnintendoswitch)

**Q:** What is the difference between the the py versions of the scripts and the non py_ versions.

**A:** The py_ versions can be more up-to-date, however it requires [Python 3.X](https://www.python.org/downloads/) since it hasn't been packaged into an exe using PyInstaller. The py_ version also lets you make edits to certain aspects of the scripts.

**Q:** What edits can be done with the py_ version?

**A:** For example, you can edit sizes.py to add rules for texture resizing. If you want a certain path to be 2K, you can set a rule.

**Q:** How do I use the py_ version?

**A:** Simply look at the scripts, instead of using convert_mod for example you can use py_convert_mod.

**Q:** How can I speed up the conversion process?

**A:** Inside the root of your toolkit you will find `setting.ini`, you can open this and change the thread count to speed up the process up. Be careful with setting high thread counts, it can cause issues!

**Q:** When the toolkit starts to converting audio it gives me errors, how do I fix this?

**Example:**

`Exception in thread Thread-30995:
Traceback (most recent call last):
  File "threading.py", line 917, in _bootstrap_inner
  File "threading.py", line 865, in run
  File "job_manager.py", line 64, in JobWorker
    job.Run()
  File "job_manager.py", line 28, in Run
    retVal = self.m_Func(*self.m_Args)
  File "convert_sound_zappa.py", line 160, in ConvertSound
    return ConvertSound_Internal(filepath_without_extension)
  File "convert_sound_zappa.py", line 130, in ConvertSound_Internal
    channels = WAV2DSP(filename_wav, filename_dsp0, filename_dsp1)
  File "convert_sound_zappa.py", line 23, in WAV2DSP
    with open(filename_wav, "rb") as wav_file:
FileNotFoundError: [Errno 2] No such file or directory: 'c:\\users\\xxx\\downloads\\skyrim\\toolkitrelease\\mergedmods_convertedandpacked\\sound\\voice\\mergedmods.esp\\cyrmaleargonian\\cyrwicomme_cyrwicommentpla_00072519_1.wav'`

**A:** Lower your thread count inside of settings.ini.

**Q:** How do I change the default texture size? (1K, 2K).

**A:** The toolkit will resize your textures based on what you specify. Open settings.ini and change `defaultsizelimit` to `1048576` for 1K and `4194304` for 2K. **Anything above 1K can cause freezing issues!**

**Q:** When converting mods, can I mix and match converted mods and non converted?

**A:** Do not do this! If your mod is already converted you can create issues by reconverting them.

**Q:** The toolkit said a file could not be found, why?

**A:** You are probably converting a file that is already converted. Do not reconvert converted files.

**Q:** How do I fix MSVCR100.dll error?

**A:** Download [this.](https://www.microsoft.com/en-gb/download/details.aspx?id=8328)

**Q:** I can't find the Creation Kit to extract `HavocBehaviourPostProcess.exe` for my animations! Can you just add it to the toolkit?

**A:** No due to copyright reasons, the Creation Kit can be found inside of [Bethesda Launcher.](https://bethesda.net/game/bethesda-launcher)

**Q:** Do I need Skyrim SE to merge plugins? (.esp, .esm).

**A:** In order to use zMerge you need to own Skyrim SE on PC.

**Q:** Why is the toolkit marking .esp directory's to be deleted?!

**A:** This is part of the cleanup process to reduce unnecessary space. **It is crucial to include the .esp and .esm files with your mods before converting! If you don't it will delete files you need.**

**Q:** I have a 64 bit animation that failed to convert, how do I fix this?

**A:** Source out the same mod from Oldrim (Skyrim Legendary Edition), replace the 64 bit animation with the Oldrim animation.