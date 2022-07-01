## Differences to official CE/EE
CoreELEC and EmuELEC kernel and system images in HybridELEC are mostly provided AS-IS, which means there's basically no extra advantages/disadvantags other than supporting side-by-side dual-boot, but there are some noticable tweaks other than the bootup process modification

**Some minor yet important changes were made to make dual-boot possible and therefore official CE/EE kernel/system images can't be mixed with HE kernel/system images**
1. CoreELEC (from official CE)
    1. ceemmc is removed. This is due to the different partiton layout than official CoreELEC images, and ceemmc is hard-coded for 512M system partition. 
    2. A button "Reboot to EmuELEC" is added in the kodi power button menu
2. EmuELEC (from official EE)
    1. A button "REBOOT TO COREELEC" is added in the EmulationStation quick access menu
    2. A [fs-resize fix](https://github.com/EmuELEC/EmuELEC/commit/bf4536c55951820dc30eee8d4232550799bb962d) is backported
3. Both
    1. Storage partition is mounted to /data instead of /storage, a corresponding subfolder is bind-mounted to /storage
    2. fs-resize will check for .please-resize-me under /data instead of under /storage
    3. Auto-updates are disabled and can't be enabled since this is a community build
    3. **ALL** installation to emmc methods are removed