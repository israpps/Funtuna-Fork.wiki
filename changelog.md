
# [1.0.0]

+ __Funtuna Configurator:__
    - _Changed Skin_
    - _configuration_
Now the configurations will be stored at _FUNTUNA.CNF_ instead of _FMCB.CNF_ (To avoid conflicts with FreeMcBoot when saving configs to mass:/)
		
     - _disable timestamp-manipulation feature:_
  it's causing compiling issues so i had to disable it untill HWNJ helps me to solve that or i find out the answer on my own
		
+ __BOOT.ELF:__
	- _Graphic interface:_
	  Restored config reading for Top delimiter, bottom delimiter and both cursors (no more hardcoded Text)
	- _USB Drivers:_
	  if FUNTUNA cant find the USB drivers at **_mc?:/BOOT/_** it will try to find them at **_mc?:/SYS-CONF/_**
			
			
			
	- _Launch keys:_
	hardcoded launch keys modified:
       _the original hardcoded paths for **AUTO** include _**mc?:/BOOT/BOOT**_ ELF at path 2
					if funtuna cant find the config file (or the config doesn't have entries for AUTO launch keys) 
                    and there isnt an elf file located at **_mass:/BOOT/BOOT.ELF_** funtuna will launch himself causing an endless loop.
                    now the hardcoded AUTO LK launches **_Mc0:/BOOT/ULE.ELF_** instead of Funtuna_
                    
+ __FORTUNA:__
      - _Icon file:_
the Fortuna Icon file wont be at  _"BOOT"_ anymore, it will be located at _"BXEXEC-FUNTUNA"_
__DONT TOUCH ANYTHING INSIDE THAT FOLDER__
			
			
			
***			
			
			
			
# [1.0.4]
+ __First of all:__
From now on the download file won't be hosted at PSX-place anymore, the download will redirect you to  the GitHub repositorium.

+ __Release package:__
The contents of the release package will be located at the folder __Release in the repositorium, and it will be packed and deployed to the release section trough a github workflow.
Now everyone can make pull requests to change/update/reorganize the contents of the release package (those pull requests must be solely to change  the contents of the release folder)


+ __BOOT.ELF:__
   - _Added %VER% variable:_
       Now the substring `%VER%` will be replaced by the internal versión number (by now only available for TOP DELIMITER).


+ __ULE.ELF:__
       - Replaced uLaunchELF 4.43a 41e4ebe with 4.43a_ISR rev1

+ __CFG.ELF:__
       - Re-added missing feature related to USB-Drivers


# [1.0.7]

+ CFG.EFL
  - minor changes to code

  - eliminated integrated icon files to reduce size (those where unused files)
+ BOOT.ELF
  - replaced "loading" logo with a black rectangle to reduce size (that logo was unused, all the code related to that logo will be eliminated soon

)
# [1.0.9]

+ added first memory card anihilator backup image to make installation easier for noobs

+ replaced PSU_ule.elf

    **before:** _uLaunchELF 4.37_ 
+
    **now:** _wLaunchELF 4.43a_ISR rev1_
