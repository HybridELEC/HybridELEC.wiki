This is basically the same as official CE/EE image, but note **there's some differences about the dtb**
1. Download a full image (*.img.gz) from releases page
2. Decompress the image, to get a .img file (if you are using BalenaEtcher you can skip this step and use the .img.gz file directly, you can also pipe decompression with writing process if you're using Linux)
2. Flash the full image to any USB drive/SD card you want to use  
    1. A SDXC card with U3/A2 mark is suggested if you want best experience of EmuELEC
    2. A USB 3.0 pendrive with at least 10MB/s random I/O is suggested if you don't want a chokey experience (An opposite example is Kinston's DT 100G3, this sucker takes almost half an hour to setup, and running games later feels like hell)
    3. A spin-drive or high-performance NVMe drive in an enclosure is not suggested as it may overburn the limited power supply capacity on the box and fry it. The capacitor in my box makes a dangerous noice when I use a Samsung 960 EVO in a USB3.2 NVME-UAS enclosure, and I'm sure you don't want to hear it.
4. Open the HYBRIDELEC partition and do some tweaks
    1. Find a corresponding dtb in ce_device_trees, place it as ce_dtb.img in the root folder
    2. Find a corresponding dtb in ee_device_trees, place it as ee_dtb.img in the root folder
5. Eject the drive, and plug it onto a powered off compatible Amlogic box
6. Hold the reset button and plug the power