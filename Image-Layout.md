The image of HybridELEC is different from BOTH CoreELEC and EmuELEC. This document will compares the differences between them:

## First partition (system)
| Distro          | CoreELEC       | EmuELEC        | HybridELEC        |
|-----------------|----------------|----------------|-------------------|
| Filesystem      | FAT32          | FAT32          | FAT32             |
| Label           | COREELEC       | EMUELEC        | HYBRIDELEC        |
| Size            | 512MiB         | 2GiB           | 2GiB              |
| Mountpoint      | /flash         | /flash         | /flash            |
| U-boot script   | aml_autoscript | aml_autoscript | aml_autoscript    |
| Startup script  | cfgload        | cfgload        | cfgload           |
| CE kernel       | kernel.img     | -              | ce_kernel.img     |
| EE kernel       | -              | kernel.img     | ee_kernel.img     |
| CE system       | SYSTEM => /    | -              | ce_SYSTEM => /    |
| EE system       | -              | SYSTEM => /    | ee_SYSTEM => /    |
| CE device trees | device_trees/  | -              | ce_device_trees/  |
| EE device trees | -              | device_trees/  | ee_device_trees/  |
| CE dtb          | dtb.img        | -              | ce_dtb.img        |
| EE dtb          | -              | dtb.img        | ee_dtb.img        |
| CE configs      | config.ini     | -              | ce_config.ini     |
| EE configs      | -              | config.ini     | ee_config.ini     |
| CE resolution   | resolution.ini | -              | ce_resolution.ini |
| EE resolution   | -              | resolution.ini | ee_resolution.ini |
| EE fs mark      | -              | ee_fstype      | ee_fstype         |

You should copy the corresponding dtbs (ce_dtb.img, ee_dtb.img) by yourself after burning the image. The EE fs mark is only needed if you want to use a non-default fs for the third EEROMS partition.

## Second partition (storage)
| Distro     | CoreELEC  | EmuELEC      | HybridELEC                |
|------------|-----------|--------------|---------------------------|
| Filesystem | ext4      | ext4         | ext4                      |
| Label      | STORAGE   | STORAGE      | STORAGE                   |
| Size cal.  | Remaining | Min(rem, 2G) | Min(rem, 2G)              |
| Size max.  | inf       | 2G           | 2G                        |
| Mountpoint | /storage  | /storage     | /data                     |
| Subfolders | -         | -            | coreelec, emuelec         |
| CE bind    | -         | -            | /data/coreelec => /storage|
| EE bind    | -         | -            | /data/emuelec => /storage |

Different from CoreELEC/EmuELEC, where /storage will only be bind-mounted in internal installation, the /storage will always be bind-mounted in HybridELEC.

## Third partition (roms)
| Distro       | EmuELEC                  | HybridELEC               |
|--------------|--------------------------|--------------------------|
| FS supported | FAT32, ext4, exFAT, NTFS | FAT32, ext4, exFAT, NTFS |
| FS default   | FAT32                    | FAT32                    |
| Label        | EEROMS                   | EEROMS                   |
| Size         | Remaining                | Remaining                |
| Mountpoint   | /storage/roms            | /storage/roms            |
| BK. mtpoint  | /var/media/EEROMS        | /var/media/EEROMS        |

The EEROMS partitions will be mounted to /var/media/EEROMS instead if you have other roms drives.

## Summary
The image of HybridELEC has a different layout from both CE and EE. Inside of it is a MSDOS partition table with two partitions (mountpoint is in bracket):
- **HYBRIDELEC** (=>**/flash**): 2G fat32 partition that contains kernel and system images, the files/folders with * mark does not exist and should be created by user
    - **ce_kernel.img** kernel for modified CoreELEC, abootimg V0
    - **ee_kernel.img** kernel for modified EmuELEC, abootimg V0
    - **ce_SYSTEM** (=>**/**) squashfs system image for modified CoreELEC, lzo level 9
    - **ee_SYSTEM** (=>**/**) squashfs system image for modified EmuELEC, lzo level 9
    - **ce_dtb.img*** dtb for modified CoreELEC
    - **ee_dtb.img*** dtb for modified EmuELEC
    - **ce_device_trees** this contains all device trees for CE
    - **ee_device_trees** this contains all device trees for EE
 - **STORAGE** (=>**/data**): <=2G (with dedicated ROMS partition) or auto-filling ext4 partition that contains userdata
    - **coreelec** (=>**/storage**), a folder that contains userdata of modified CoreELEC
    - **emuelec** (=>**/storage**), a folder that contains userdata of modified EmuELEC  
    */data is available in user space, thus making modification of the other OS you're not currently booting more easily. You can rm -rf /data/emuelec from CoreELEC side to easily factory-reset EmuELEC, and vice-versa*
 - **EEROMS** (=>**/storage/roms**, EE only): auto-filling fat32 or user-defined partition that contains roms, only created if drive >4G ~~can be omitted~~