This guide will show you how to mod NoNpDRM rips(such as undubs, uncensor or translation patches).

# Introduction
Mai dumps in comparison to NoNpDRM rips use decrypted files which made game modding on VITA relatively easy, but they had their flaws such as saving issue or other general problems with certain games. These issues were caused by dumping process itself - it had to modify the eboot file(relocation, plugin hooks, DLC patches, DRM removal and so on). 

NoNpDRM rips are basically 1:1 unmodified and encrypted files and thanks to that they run and play just as their legally purchased counterparts. Due to their encryption, it was speculated that game modding cannot be done anymore, and yet, just a few hours later I released first NoNpDRM mod - Persona 4 Golden Undub. As for now, 3 days have passed since plugin's release and I successfully applied 5 mods to NoNpDRM rips. This number would be higher but right now we are limited by the total number of uploaded rips.

# Requirements
* 3.60 FW
* Henkaku or Enso
* Wireless connection with the console
* NoNpDRM rip of the game you want to mod (only for games with updates/eboot patching)

# Rules in NoNpDRM modding

# Games with no updates

# Games with updates
1. Download the latest game update via Live Area and install it.
2. Open VitaShell and update it to latest version possible. 
3. Go to `ux0:/patch/` folder, using dpad select the GAMEID directory of a chosen game you want to mod and press triangle -> more -> Open decrypted.
4. Press SELECT to open FTP server (switch it under START key if you have USB connection chosen).
5. Using FTP client on PC, connect to vita, then guide to `ux0:/patch/GAMEID` directory. Make sure you open this folder and download all its contents to PC. 
5a. After you are done downloading, hex edit the `eboot.bin` file, if it starts with `SCE` then you decrypted files correctly!
6. Remove `/sce_sys/keystone` and `/sce_sys/clearsign` files from the directory you just downloaded on your PC.
7. Remove `ux0/patch/GAMEID` on your Vita's memory card/microSD card. 
8. Replace or add modded files (undub or any other kind of mod) in the directory where you downloaded all decrypted files.
9. Upload `/gameid/` directory you just modded back to vita to `ux0:/patch/` so its `ux0:/patch/GAMEID/*.*` again. 
10. Run and check if mod/game works. If it does, then congratulations. You are done :)

# Saving memory space while using nonpdrm mods


# Eboot modding
Currently not possible.

# Useful tools

# Credits and thanks
* s1cp for the /update/ trick he documented long time ago.