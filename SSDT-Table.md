SSDT table defines the hardware topology of your computer. Your firmware typically comes with one or more SSDTs, which have already defined your CPU, PCIe devices, disks, USB controllers, etc. To make DRIPS work, you need to insert one more SSDT containing the definition of the Intel PEP device. The PEP device also need some configuration because it manages the power state of other components, these configuration also resides in the SSDT. Your final goal is to implement [Microsoft's platform requirements for modern standby](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/platform-design-for-modern-standby#platform-requirements-for-modern-standby).

# Write Your Own SSDT

It's recommended that you start with an [example file](https://github.com/Jamesits/DRIPSEnabler/blob/master/tables/SSDT/Apple/MacBookPro_A1502_ME866LL/IntelPEP.dsl). In best cases you only need to change the devices' name and their quantities depending on what you have on your computer. Every device have some constraints following it, the format of which can be found at [INTEL ACPI LOW POWER S0 IDLE](https://uefi.org/sites/default/files/resources/Intel_ACPI_Low_Power_S0_Idle.pdf) table 7, 8 and 9.

If you are using Windows, you can find the device name of a device in `devmgmt.msc` -> device properties -> Details -> BIOS device name. Under macOS, use `/usr/sbin/ioreg`. You can also look up device names in ACPI SSDT/DSDT tables. Full name is not always needed; for example my SSD's full device name is `\\_SB.PCI0.RP06.SSD0`; only `\\_SB.PCI0.RP06` is needed in SSDT.

For `DEVY` section, you need to find the device name of the following devices:
* Every of your non-HT CPU cores
* GPU
* USB controller (might not needed)
* HDD/SSD
* WiFi, Camera and other PCIe connected devices

For `BCCD` section, you need to define your system disk device.

Other parts usually work without any changes.

Resources:
* [ACPI Source Language reference](https://acpica.org/sites/acpica/files/asl_tutorial_v20190625.pdf)
* [FreeBSD Wiki](https://wiki.freebsd.org/Laptops) have a lot ACPI table dumps for different devices; you can find one with the same generation CPU of your hardware to start with
* [rweverything](http://rweverything.com/) let you view and dump ACPI tables easily under Windows
* [Directed power management for PCIe devices](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-hardware-for-modern-standby#powering-down-the-devices-outside-the-soc): Information on PCIe devices

# Debugging / Verification

There are a few things that you need to check to make sure your SSDT is correct.

## Boot Windows

The very first step is to get Windows to boot. If Windows resets itself during boot animation, your SSDT is probably wrong. (On next boot Windows might ask you if you want to reset the system; you can ignore it and click "turn off".)

## Intel PEP Device

In Device Manager (`devmgmt.msc`), check if `Intel(R) Power Engine Plug-in` shows up in `System devices` catagory. This is the first sign your SSDT is working.

## Windows Sleep Study Report

Manually put your computer into sleep for at least 10 minutes. Then generate a sleep report using `powercfg /sleepstudy` and view at `C:\Windows\system32\sleepstudy-report.html`.

Find the last few entries with a title `System Power State: Modern Standby`. If DRIPS is available, there will be a `DRIPS Histogram` followed by some diagnostic data.

* `Unregistered Device`: remove them from SSDT hardware definition; they are not needed or cannot be power managed
* Unable to sleep: See [Modern standby SleepStudy common problem examples](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby-sleepstudy-common-problem-examples) and [Prepare software for modern standby](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/prepare-software-for-modern-standby)