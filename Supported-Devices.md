Since HybridELEC just combines CoreELEC and EmuELEC into a single side-by-side dual-bootable image, the device supported must be both supported by CoreELEC and EmuELEC. There're some extra points to notice about the support status:

1. Only generic Amlogic-ng device is supported.
2. Non-generic devices that require specified images (Odroid N2(+), Odroid C4, Odroid HC4, LaFrite, LaPotato, Radxa Zero) can't be supported since I don't have any of them for validation.
3. Devices that are listed as [Supported Devices](https://wiki.coreelec.org/#supported_devices) or [Generic Devices](https://wiki.coreelec.org/#generic_devices) for CoreELEC and EmuELEC has nothing to do with their support status in HybridELEC.

The support here only means compatibility, and not neccessarily with hand-holding support advices, tutorials, etc like you would expect from CoreELEC and EmuELEC.   

HybridELEC is a **personal project** and I won't accept any fund/device donation. No donation = no expectation, no heavy responsibility, no half-forced tons of time wasted on testing various different devices. That's the main reason why I won't give the same level of support like CoreELEC and EmuELEC. 

If you want to know, these are the devices I have and bought with my own money, I don't recommend any of them because each of them are actually made with bad quality and far from what I think is needed for a good CE/EE box:
1. Xiaomi Mibox3/3c (MDZ-16-AA). S905(gxbb) 1G+4G. The bootloader is locked. My main media box in living room.
2. BesTV R3300L. S905L(gxl) 1G+8G. The ram is too small, needs extra hack for -ng kernel to work. My main test device.
3. HK1 Rbox X4. S905X4(sc2) 4G+32G. The build quality is too bad, high temp, doesn't support SDXC, loose USB3.0 port.
