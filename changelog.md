# [1.0.0]

+ __Funtuna Configurator:__
    - _Changed Skin_
    - _configuration_
Now the configurations will be stored at FUNTUNA.CNF instead of FMCB.CNF (To avoid conflicts with FreeMcBoot when saving configs to mass:/)
		
     - _disable timestamp-manipulation feature:_
  it's causing compiling issues so i had to disable it untill HWNJ helps me to solve that or i find out the answer on my own
		
+ __BOOT.ELF:__
	- _Graphic interface:_
	  Restored config reading for Top delimiter, bottom delimiter and both cursors (no more hardcoded Text)
	- _USB Drivers:_
	  if FUNTUNA cant find the USB drivers at mc?:/BOOT/it will try to find them at mc?:/SYS-CONF/
			
			
			
	- _Launch keys:_
	hardcoded launch keys modified:
       _the original hardcoded paths for AUTO include mc?:/BOOT/BOOT ELF at path 2
					if funtuna cant find the config file (or the config doesn't have entries for AUTO launch keys) 
                    and there isnt an elf file located at mass:/BOOT/BOOT.ELF funtuna will launch himself causing an endless loop.
                    now the hardcoded AUTO LK launches Mc0:/BOOT/ULE.ELF instead of Funtuna_
                    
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
       Now the substring %VER% will be replaced by the internal versión number (by now only available for TOP DELIMITER).


+ __ULE.ELF:__
       - Replaced uLaunchELF 4.43a 41e4ebe with 4.43a_ISR rev1

+ __CFG.ELF:__
       - Re-added missing feature related to USB-Drivers




## [COMMING SOON]

Large installation images :
designed to make installation easier for noobs
It will contain funtuna, the basic ps2 software and OPL config files ready to use (maybe it'll include more stuff, but anyways, when I make it I'll detail the contents).

It might be .PSU or a memory card anihilator backup image (MCA2.0 Respects timestamps when restoring an image so there should be no problem)



