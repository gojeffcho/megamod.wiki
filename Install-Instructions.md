## Introduction

This repo and its Wiki contain in- and out-of-realm information for the Megachannel Modded Minecraft Realm (Megamod).  This realm is whitelist-enforced, meaning no player may join without being added to the whitelist.  If you are unable to connect, please contact Jeff.

## Prerequisites:

- If you haven't already, download the 12.2 vanilla launcher by going into your Minecraft launcher, then "Installations" at the top, and "(+) New"

- Under "Version", hit the dropdown and select "Release 1.12.2"

- Hit "Play" on the 1.12.2 release you just installed - it must be run at least once in order to install things properly later on


## Instructions:

- Go to http://files.minecraftforge.net/maven/net/minecraftforge/forge/index_1.12.2.html and download the `Installer` file under `Download Recommended`.

- Run the downloaded `forge-<version>-installer.jar`, which will pop up an install dialog

- Save the directory shown in the pop-up, as this is where you will need to install the mods
  
  - On Mac, it is: `/Users/<username>/Library/Application Support/minecraft`
  - On Windows, it is: `C:\Users\<username>\AppData\Roaming\.minecraft`

- Select "Install client" and click "OK"

- In the Minecraft launcher, go to "Installations" and look for your forge launcher

- Hover over the forge launcher, click the "..." at the right, and click "Edit".

  - allocate additional memory (RAM) to the launcher to support the mods by clicking "More Options" at the bottom.  Under "JVM Arguments", locate the portion that looks like `-Xmx2G` (it should be at the beginning of this text field), and change the number to the number of gigabytes of RAM to supply to the client.  For example, `-Xmx8G` allocates 8GB RAM.  4+ GB RAM is recommended.

  - if the launcher is the wrong version (e.g. 1.10.12-forge), under "Version", hit the dropdown and select the option that begins with "release 10.12.2"

  - Hit "Save".
  
- Hit "Play" on the forge launcher - it must be launched to create the `mods/` folder.

- Download the mods for the server (list at the end of this guide) and place the `.jar` files in the `mods` directory (ensure you get the version for Minecraft 1.12)

- Now you're ready to go!

## Optifine

- If you are using OptiFine (https://optifine.net/downloads), download the `.jar` for Minecraft 1.12.2 and run it _after_ completing the Forge installation instructions above.

- In your Minecraft launcher, under "Installations", hover over your Optifine launcher (for release 1.12.2), hit "..." on the right, and click "Edit"

- Under "Version", click the dropdown and select the option that begins with "release 1.12.2-forge"

- You are now running OptiFine with Forge mods!

## Mods List: 

https://www.curseforge.com/minecraft/mc-mods/baubles  
https://www.curseforge.com/minecraft/mc-mods/botania
https://www.curseforge.com/minecraft/mc-mods/biomes-o-plenty