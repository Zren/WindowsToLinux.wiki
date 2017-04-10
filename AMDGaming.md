**Testing Rig** ([PCPartPicker Build](https://ca.pcpartpicker.com/user/Shade/saved/#view=MzszK8))

* **CPU:** AMD Phenom II X4 960T Black 3.0GHz Quad-Core Processor
* **GPU:** AMD XFX R7 370
* **OS:** KDE Neon (Ubuntu 16.04)
* **GPU Driver:** Mesa 11.2.0 (Run `glxinfo | grep OpenGL` to check)

**Tags**

![](https://img.shields.io/badge/-Playable-green.svg)
![](https://img.shields.io/badge/-Needs Configuring-yellowgreen.svg)
![](https://img.shields.io/badge/-PlayOnLinux-yellowgreen.svg)
![](https://img.shields.io/badge/-Buggy-yellow.svg)
![](https://img.shields.io/badge/-FPS Drops-yellow.svg)
![](https://img.shields.io/badge/-Crashes-yellow.svg)
![](https://img.shields.io/badge/-1FPS-red.svg)
![](https://img.shields.io/badge/-Unplayable-red.svg)


# Games

## Bioshock ![](https://img.shields.io/badge/-PlayOnLinux-yellowgreen.svg) ![](https://img.shields.io/badge/-Playable-green.svg) ![](https://img.shields.io/badge/-Buggy-yellow.svg)
* Starts in 1024x768 resolution. Changing to 1080p didn't resize the window, but flipping Windowed mode on and off fixed that.
* Minor texture glitch during the plane crash.
* Water droplets are squares.
* Can only rotate 720 degrees before you stop. Looks like mouse isn't captured and fixed in the middle as it sometimes it's an invisible wall in the menu.

## Dead Island ![](https://img.shields.io/badge/-Unplayable-red.svg)
* Crashed while loading prologue.

## Dota 2 ![](https://img.shields.io/badge/-Playable-green.svg)

## FTL: Advanced Edition ![](https://img.shields.io/badge/-Playable-green.svg)
* GoG
  * Installer needs the executable permission (or run in terminal with `sh filename.sh`).
  * Installer assumed GTK `murrine` theme was installed, used a win98-like default instead.

## Guild Wars 2 ![](https://img.shields.io/badge/-PlayOnLinux-yellowgreen.svg) ![](https://img.shields.io/badge/-10FPS-red.svg)
* Run the launcher with `nice -n 19 COMMAND` so it doesn't take over the entire system. Other processes will still lag event with that though.
* Wine Settings > Check Virtual Desktop
* PlayOnLinux Configuration
  * Auguments `-dx9single -autologin -forwardrenderer`
  * wine-staging + "Enable CMST for better graphic performance"
* Still only runs at 1-20 FPS (unplayable)

## Half Life 2 ![](https://img.shields.io/badge/-Playable-green.svg)
* Froze once during "follow freeman" rooftop. [Step 49 in this walkthrough](http://www.visualwalkthroughs.com/halflife2/followfreeman2/followfreeman2.htm). Pure chance since I'd been running all over that area beforehand. First time I've tried playing HL2 after suspending my PC. Managed to complete the game after rebooting without issues.

## Insurgency ![](https://img.shields.io/badge/-Playable-green.svg) ![](https://img.shields.io/badge/-FPS Drops-yellow.svg)
* Models lost textures after map change (compositor on) (map: vertically) (2 times)
* Sinjar Night Push has FPS Drops to 15FPS from 40-60FPS
* Crashed on Sinjar Day once.
* Seige Push has FPS Drops to 10FPS from 40-60FPS

## Shadow of Mordor ![](https://img.shields.io/badge/-Unplayable-red.svg)
* AMD Cards not supported
  * Require using the following launch command with steam ([source](https://www.reddit.com/r/linux_gaming/comments/4pu3vq/shadow_of_mordor_amd_whats_still_missing/)):  
    `force_glsl_extensions_warn=true MESA_EXTENSION_OVERRIDE=GL_ARB_arrays_of_arrays %command%`
  * Crashed at second stealth kill during tutorial (on medium settings).
  * Crashed at fight fight after attack tutorial (on low settings) when looking at fire.
* With Mesa 17, runs fine.
* To skip "GPU not supported warning". We need to overwrite

```
cd ~/.steam/steam/steamapps/common/ShadowOfMordor/bin/
mv FeralLinuxMessage FeralLinuxMessage.bak
echo -e '#!/bin/bash\nexit 3\n' > FeralLinuxMessage
chmod +x FeralLinuxMessage
```

## Sid Meier's Civilization V ![](https://img.shields.io/badge/-Playable-green.svg) ![](https://img.shields.io/badge/-Needs Configuring-yellowgreen.svg)
* Cannot launch via Steam. Must launch `~/.steam/steam/steamapps/common/Sid Meier's Civilization V/Civ5XP`

## Torchlight ![](https://img.shields.io/badge/-PlayOnLinux-yellowgreen.svg) ![](https://img.shields.io/badge/-Playable-green.svg)  ![](https://img.shields.io/badge/-Needs Configuring-yellowgreen.svg)
* PlayOnLinux uses Wine 1.4.1, which did not show in the volume mixer in the taskbar. It also loaded the game without sound on the second launch (while minimized). Updating it to Wine 1.9.16-staging fixed it.

## Transistor ![](https://img.shields.io/badge/-Playable-green.svg)
* Screen froze once when arranging skills.

## TF2 ![](https://img.shields.io/badge/-Crashes-yellow.svg) ![](https://img.shields.io/badge/-Unplayable-red.svg)
* Randomly freezes, requiring hard reboot (3 times)


## The Binding of Isaac ![](https://img.shields.io/badge/-PlayOnLinux-yellowgreen.svg) ![](https://img.shields.io/badge/-Playable-green.svg)

## The Elder Scrolls V: Skyrim ![](https://img.shields.io/badge/-PlayOnLinux-yellowgreen.svg) ![](https://img.shields.io/badge/-Crashes-yellow.svg) ![](https://img.shields.io/badge/-Playable-green.svg) ![](https://img.shields.io/badge/-Needs Configuring-yellowgreen.svg)
* PlayOnLinux Configuration
  * wine-staging
  * Go to Wine Settings > Staging Tab > Enable CESV for a performance boost.
  * Install d3dx9, and every direct____ audio package you see. I also tried installing the directx installer package but I'm not certain it did anything. You need to install the audio ones to fix the character dialog.
* [Subscribe to SkyUI](https://steamcommunity.com/sharedfiles/filedetails/?id=8122) in the Steam Marketplace. Run the Skyrim Launcher once to download the mod, then exit. The default UI tended to crash my PC.
* Download the [SKSE installer](http://skse.silverlock.org/). PlayOnLinux > "Explore Steam/Skyrim disk". Copy the installer into the disk. Open Steam in PlayOnLinux. Go to Skyrim in your library > Properties > Local Files > Explore Files to open explorer.exe. Navigate to the skse_installer and run it. Then go to PlayOnLinux configuration and create a new launcher pointing to skse_launcher.exe.
* Has crashed so many times while exploring...

## Trine ![](https://img.shields.io/badge/-Playable-green.svg)

