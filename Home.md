This guide will show you how to mod NoNpDRM rips and purchased games/cart games(mods such as undubs, uncensor or translation patches).

# Introduction
Mai dumps in comparison to NoNpDRM rips use decrypted files which made game modding on VITA relatively easy, but they had their flaws such as saving issue or other general problems with certain games. These issues were caused by dumping process itself - eboots were badly dumped from vita memory and then auto-modified(relocation, plugin hooks, DLC patches, DRM removal and so on). 

NoNpDRM rips are basically 1:1 unmodified and encrypted files and thanks to that they run and play just as their legally purchased counterparts. Due to their encryption, it was speculated that game modding cannot be done anymore, and yet, just a few hours later I released first NoNpDRM mod - Persona 4 Golden Undub. As for now, 3 days have passed since plugin's release and I successfully applied 5 mods to NoNpDRM rips. This number would be higher but right now we are limited by the total number of uploaded rips.

**21.03.2018 - Since 3.65 enso updater has been released and 3.61+ fixed /patch/ method this tutorial will be rewritten to use RePatch instead (which works on both 3.60 and 3.65). This method will also do not require you to decrypt updates like 3.60 patch method did.**

# Requirements
* Vita with 3.60 ENSO or 3.65 ENSO installed,
* RePatch Plugin by Dots.

# Rules in NoNpDRM modding
To be added

# Using RePatch plugin to mod encrypted games
1. Download latest RePatch plugin from [>>> HERE <<<](https://github.com/dots-tb/rePatch-reDux0/releases/latest), transfer it to your vita and add it under *KERNEL section of your config.txt, then reboot your Console,
2. Make a new directory on your ux0: `ux0:/rePatch`
3. In `ux0:/rePatch/` make new directory with GAMEID of the game you want to mod,
4. In the directory you created (example: `ux0:/rePatch/PCSE00120/`) place decrypted and modded files, remember to exclude sce_sys directory,
5. That should be it, now run your game and enjoy the mod you just installed!

# Saving memory space while using mods
If you did test the mod and it is working, make sure all modded files in `ux0:/repatch/GAMEID` contain full game's data. (have similar or bigger file size to the files in `/app/GAMEID`). If they do (in case of undubs for example), simply remove files from `ux0:/app/GAMEID` that have their counterparts in `ux0:/patch/GAMEID`. Vita will always load files in `/repatch/` instead of `/app/` or `/patch/` if they are present. This applies only to the files that have been modded.  
**Keep other files and directories like `eboot.bin`,`/sce_modules/` and `/sce_sys/` in `/app/GAMEID/`**

# Eboot modding
Very limited, but possible. To be added.

# Obtaining decrypted game assets from NoNpDRM rips THROUGH VITASHELL [decryption on console].
1. Open VitaShell and update it to latest version possible. 
2. Go to `ux0:/app/` [or `ux0:/patch/`] folder, using dpad select the GAMEID directory of a chosen game you want to obtain assets from and press triangle -> more -> Open decrypted.
3. Press SELECT to open FTP server (switch it under START key if you have USB connection chosen).
4. Using FTP client on PC, connect to vita, then guide to `ux0:/app/GAMEID` [or `ux0:/patch/GAMEID`] directory. Make sure you open this folder and download all its contents to PC. 
5. (optional)After you are done downloading, check if files are indeed decrypted if hex of `eboot.bin` file, starts with `SCE` then you decrypted files correctly!

# Obtaining decrypted game assets from NoNpDRM rips THROUGH PSVPFSTOOLS [decryption on PC].
To be added

# Useful tools
To be added

# Credits and thanks
* Dots for his RePatch plugin, without it modding wouldn't be possible on 3.65,
* Whole Vita modding community,
* s1cp for the /patch/ trick he documented long time ago.