**Warning: This is NOT a hand-holding tutorial and the reader is expected to thoroughly understand how Linux works and boots**


## Requirement
### Experience & Knowledge
1. Can install Arch Linux on x86-64 EFI platforms with kernel as EFISTUB directly without refering to [Installation Guide](https://wiki.archlinux.org/title/installation_guide) at all (Proof that you can build up a bootable Linux and know kernel bootup arguments)
2. Can migrate Linux distro on x86-64 platforms, especially between different bootup environments (EFISTUB -> legacy+GRUB, legacy+GRUB -> systemd-boot, etc) without referting to Arch's [System backup](https://wiki.archlinux.org/title/System_backup) doc, or Ubuntu's [rsync](https://help.ubuntu.com/community/rsync) doc. (Proof that you can migrate Linux installation, and understand that different bootup environment has different configs)
3. Have read the document os [ampart](https://github.com/7Ji/ampart), and know its syntax.

### Device
1. Your device must be supported by the generic Amlogic-ng image of **both** CoreELEC and EmuELEC. This is the same requirement as HybridELEC itself. If you've managed to make HybridELEC to work on other devices, you yourself should adapt the installation method for those devices.
2. The internal storage of your device must be emmc, and must be recognizable by CE and EE's kernel (block devices like ``bootloader``, ``env``, ``logo``, ``misc``, etc should be present under ``/dev``, and they should be also present under ``/sys/block/mmcblk0``)
3. There must be no MBR or GPT on your emmc, and only Amlogic's proprietary emmc partition table (``parted`` should report ``Error: /dev/mmcblk0: unrecognised disk label`` for emmc device ``mmcblk0``)
4. (Optional) Your device should have network accessibility for file transfer
5. You should have SSH/serial connection to your box. You could in theory also use ``fbterm`` provided by EmuELEC directly.

### Tools
1. A Linux machine, physical or virual, x86 is best, but even Termux on an Android phone should do the trick
2. A tool to get a terminal from the box, either via SSH or serial, CLI tool like ``openssh``, or GUI tool like ``PuTTY``, ``xShell``, etc
3. [ampart](https://github.com/7Ji/ampart/releases/tag/v0.1.1). This is an open-source partition tool I wrote that supports Amlogic's proprietary emmc partition format. **You should test ampart on a x86 machine first** with the dumped image of your whole emmc or reserved partition to confirm ampart works on it. You can either use the x86-64 release or build by yourself (just ``git clone`` and ``make``)  
    Commands to get ampart on the EE side of HybridELEC:
    ````
    wget https://github.com/7Ji/ampart/releases/download/v0.1.1/ampart-v0.1.1-aarch64-EmuELEC-v4.5.xz -O- | xz -cdk > ampart
    chmod +x ampart
    ````
    Commands to get and build ampart on a Linux machine:
    ````
    git clone https://github.com/7Ji/ampart.git
    cd ampart
    make
    ````
4. File transfer tool, CLI tool like ``scp``, or GUI tool likee ``WinSCP``, ``FileZilla``, etc
5. (Optional) ``mkimage`` binary on your Linux machine, provided by ``uboot-tools`` package on ArchLinux, ``u-boot-tools`` package on Debian/Ubuntu

## Installation
### Partitioning
The **system**, **storage** and **roms** partitions below in this part refer to the partition that contains kernel and system images and the partition that contains userdata, with prefix **int::** for those on emmc, and **ext::** for those on SD/USB. please read the image layout of HybridELEC first: https://github.com/7Ji/HybridELEC/wiki/Image-Layout

**size::system** refers to the sum of essential files under **ext::system** + ~5M (The minimum overhead of FAT32, but I suggest 32M for safety)

We will need at least a system and a storage partition on the emmc for emmc boot, use ``ampart`` to get your current partition layout to know your current Android parition layout:
````
==============================================================
NAME                          OFFSET                SIZE  MARK
==============================================================
bootloader               0(   0.00B)    400000(   4.00M)     0
  (GAP)                                2000000(  32.00M)
reserved           2400000(  36.00M)   4000000(  64.00M)     0
  (GAP)                                 800000(   8.00M)
cache              6c00000( 108.00M)  20000000( 512.00M)     2
  (GAP)                                 800000(   8.00M)
env               27400000( 628.00M)    800000(   8.00M)     0
  (GAP)                                 800000(   8.00M)
logo              28400000( 644.00M)   2000000(  32.00M)     1
  (GAP)                                 800000(   8.00M)
recovery          2ac00000( 684.00M)   2000000(  32.00M)     1
  (GAP)                                 800000(   8.00M)
rsv               2d400000( 724.00M)    800000(   8.00M)     1
  (GAP)                                 800000(   8.00M)
tee               2e400000( 740.00M)    800000(   8.00M)     1
  (GAP)                                 800000(   8.00M)
crypt             2f400000( 756.00M)   2000000(  32.00M)     1
  (GAP)                                 800000(   8.00M)
misc              31c00000( 796.00M)   2000000(  32.00M)     1
  (GAP)                                 800000(   8.00M)
boot              34400000( 836.00M)   2000000(  32.00M)     1
  (GAP)                                 800000(   8.00M)
system            36c00000( 876.00M)  80000000(   2.00G)     1
  (GAP)                                 800000(   8.00M)
data              b7400000(   2.86G) 11ac00000(   4.42G)     4
==============================================================
````
As you can see there's many partitions on the emmc, we have many possible partition layouts we could use, if we want to migrate our **ext::system** and **ext::storage** partitions to emmc:
(**You can only do one of the following method, don't do multiple methods together**)
1. If you don't want to touch the emmc partition table, we can leave the partition layout as-is, and use existing partitions for **int::system** and **int::storage**. In this case we can migrate **ext::system** to internal emmc partition **system**, and **ext::storage** and **ext::roms** to internal emmc partition **data**  
    Format the **int::system** partition as it is most likely not FAT32
    ````
    mkfs.vfat /dev/system
    ````
    Format the **int::storage** partition as we don't need the Android data
    ````
    mkfs.ext4 -m 0 /dev/data
    ````
    Note: You can only use this method if the size of **int::system** partition is greater than **size::system**

2. If you want triple boot with Android and **data** is an ext4 partition, we can shrink the **data** partition, use it as **int::storage**, and create a new partition after it to be used as **int::system**
    1. Fix problems on the **data** partition first: 
        ````
        e2fsck -f /dev/data
        ````
    2. Shrink the **data** partition by the size you'll need for **int::system**, the minimum you can go is **size::system**: 
        ````
        resize2fs /dev/data 3298M
        ````
    3. Create the new **int::system** partition
        ````
        ./ampart --update /dev/mmcblk0 ^-1:::-1226M: ^-1%:hybrid_storage hybrid_system:::
        ````
        Notice that we duplicate the previously last partition to ``hybrid_storage``, this is for easier seeking for the **int::storage** as we don't want to mess up the label of existing ``data`` partition to break the Android installation. You can keep using data, though.   
        The name ``hybrid_storage`` and ``hybrid_system`` here can be changed according to your personal likes, but make sure they don't conflict with existing names
    4. Format the newly created **int::system** partition
        ````
        mkfs.vfat /dev/hybrid_system
        ````
3. If you want maximum disk utilization, we can create a new partition table that only includes **int::system**, **int::storage** and optionally **int::roms**
    1. Re-partition the emmc
        ````
        ./ampart /dev/mmcblk0 system::1226M:2 data:::
        ````
        The name ``system`` and ``data`` here can be changed according to your personal likes, but make sure they don't conflict with existing names
    2. Format the newly created **int::system** partition
        ````
        mkfs.vfat /dev/system
        ````
    3. Format the newly created **int::storage** partition
        ````
        mkfs.ext4 -m 0 /dev/data
        ````
    4. If you've created **int::roms**, format it
        ````
        mkfs.ext4 -m 0 -L EEROMS /dev/roms_name
        ````
### Deployment
Create a temporary folder for the **int::system** partition, and mount it
````
mkdir /tmp/int_system
mount -o rw /dev/int_system /tmp/int_system
````
Copy essential files under **ext::system** to **int::system**
````
cp -av /flash/{aml_autoscript,cfgload,ce_kernel.img,ee_kernel.img,ce_SYSTEM,ee_SYSTEM,ce_dtb.img,ee_dtb.img} /tmp/int_system/
````
Create a temporary folder for the **int::storage** partition, and mount it
````
mkdir /tmp/int_storage
mount -o rw /dev/int_storage /tmp/int_storage
````
*Even if you're not planning to migrate userdata, you should also mount the partition to make sure the fs is created successfully*

Create the `coreelec` and `emuelec` subfolders, and make sure the permissions are correct
````
mkdir -p /tmp/int_storage/{core,emu}elec
chown root:root /tmp/int_storage/{core,emu}elec
chmod 775 /tmp/int_storage/{core,emu}elec
````
If you've created **int::roms**, create a temporary folder for it and mount it
````
mkdir -p /tmp/int_storage/emuelec/roms
mount -o rw /dev/int_roms /tmp/int_storage/emuelec/roms
````
### Migration
These are different ways to migrate your userdata depending on whether you want a new installation or not (**You can only do one of the following method, don't do multiple methods together, except 4 can be combined with others**)
1. Migrate both systems' userdata, excluding roms
    ````
    rsync -qaHSx --exclude='emuelec/roms/*' /data/. /tmp/int_storage
    ````
2. Migrate only CE's userdata
    ````
    rsync -qaHSx /data/coreelec/. /tmp/int_storage/coreelec
    ````
3. Migrate only EE's userdata
    ````
    rsync -qaHSx /data/emuelec/. /tmp/int_storage/emuelec
    ````
4. Migrate EE's roms (from a EE boot)
    ````
    rsync -qaHSx /storage/roms/. /tmp/int_storage/emuelec/roms
    ````
    or (if external roms is detected, and **ext::roms** is not mounted to /storage/roms anymore) 
    ````
    rsync -qaHSx /var/media/EEROMS/. /tmp/int_storage/emuelec/roms
    ````

### Bootup configuration
We'll need to modify the [cfgload](https://github.com/7Ji/HybridELEC/blob/hybrid-ng/bootloader/Generic_cfgload.src) according to the partition layout, download the [raw file](https://github.com/7Ji/HybridELEC/raw/hybrid-ng/bootloader/Generic_cfgload.src) on your Linux machine and modify the line 18:
````
if test "${ce_on_emmc}" = "yes"; then setenv rootopt "BOOT_IMAGE=${hybrid_kernel} boot=/dev/he_system disk=/dev/he_storage"; fi
````
The ``/dev/he_system`` and ``/dev/he_storage`` here should be modified for the corresponding partitions for your **int::system** and **int::storage**. E.g. if you use ``system`` as **int::system** and ``data`` as **int::storage**, then it should be modified to:
````
if test "${ce_on_emmc}" = "yes"; then setenv rootopt "BOOT_IMAGE=${hybrid_kernel} boot=/dev/system disk=/dev/data"; fi
````
After you've modified the file and save it, you need to compile it to  u-boot legacy uImage
````
mkimage -A arm64 -O linux -T script -C none -d Generic_cfgload.src cfgload
````
Then you need to upload the cfgload to the device:
````
scp cfgload YOUR_DEVICE_IP:/tmp/int_system/
````
Additionally, if there's no Android on the emmc anymore, you may want to update the bootup command for Android to CE/EE/HE instead:
````
fw_setenv storeboot run cfgloademmc
````
### Reboot
Make sure all I/O writes are synced to underlying drives:
````
sync
````
Optionally set next reboot to internal
````
fw_setenv bootfromnand 1
````
Actually reboot
````
reboot
````