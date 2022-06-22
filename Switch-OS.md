## EmuELEC -> CoreELEC
### GUI (EmulationStation)
1. Make sure you are at the main menu of EmulationStation (You can see various different systems like NES, SNES, etc)
2. Press SELECT button you've configured (not neccessarily the SELECT button on your controller, if you've configured it to be another button)
3. In the QUICK ACCESS menu that pops up, click REBOOT TO COREELEC, and confirm YES
### CLI (SSH/Serial)
1. Execute ``hybrid_reboot_ce``, this should set the next bootup target to CoreELEC
2. Optionally reboot your box with ``reboot``

## CoreELEC -> EmuELEC
### GUI (Kodi)
1. Make sure you are at the main menu of Kodi (You can see sidebars like Movie, Music, and CoreELEC logo at the top-left corner)
2. Click the power button icon at the top-left corner, below the CoreELEC logo
3. In the menu that pops up, click Reboot to EmuELEC
### CLI (SSH/Serial)
1. Execute ``hybrid_reboot_ee``, this should set the next bootup target to CoreELEC
2. Optionally reboot your box with ``reboot``

**Notice**: the methods above only change the booting OS INSIDE HybridELC, and do not change the whole CE/EE booting order, which means the USB->SD->emmc->(Android) order is not affected. So if you have official EE on USB, and HybridELEC on SD, and you are running EE on SD, then after you select 'REBOOT TO COREELEC', you'll reboot to the official EE on USB since the order is now USB_OfficialEE->SD_HybridCE->SD_HybridEE->emmc->(Android)
