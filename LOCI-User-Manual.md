_LOCI - Lovely Oric Computer Interface_

## LOCI Device Overview
LOCI is an Oric BUS Expansion port peripheral for Oric-1/Atmos computers, providing ROM and Storage emulation of floppy and cassette devices, as well as USB peripheral support for simple HID (e.g. mouse, keyboard, game controllers) and CDC (serial, serial modem) devices.

LOCI provides a way to use modern peripherals with the 40+-year old Oric-1/Atmos computers. 

### LOCI Hardware Version
This User Manual describes the general use of LOCI hardware revision 1.3, firmware v0.1.28 and ROM v0.1.22

### Feature Details

LOCI currently supports:
* Microdrive emulation (WD179x FDC) - emulates four floppy drives for read and write of Oric .DSK files
* Cassette (tape drive) emulation - reads .TAP files at bits and bytes level by patching of Basic 1.0 and 1.1 ROM tape routines
* ROM emulation - virutally replace Oric ROM. LOCI ROM, Oric Basic1.0 Oric Basic1.1 and Mike Brown's diagnostic ROM supported.
* USB storage - access USB storage devices (thumb drives) and use as Oric disk storage
* Internal storage - 15MB of internal flash storage for user files
* ACIA emulation - exposes USB CDC modem devices to Oric as an ACIA serial port (for example [PicoWifiModemUSB](https://github.com/sodiumlb/PicoWiFiModemUSB)) 
* HID access - USB mouse and other HID devices can be accessed from Oric with new APIs
* Timing tuning - adjustments for the physical interface between LOCI and Oric (such as RV1)


### Compatibility
Oric computers known to work with LOCI:
* Oric-1 48k
* Atmos
* Nova 64
* Oric-1 16k (no .DSK emulation)

Oric computers that should work with LOCI but have not been tested:
* Pravetz 8D
> Pravetz 8D connectors are upside-down compared to other Oric computers.

Oric computers not supported by LOCI:
* Telestrat
* Dual ROM chip Oric-1
* Orics with EPROMs that do not support the ROMDIS signal

> Disclaimer: Oric computers are famously quirky and individually temperamental. Most of them are, after all, 40 years old. While LOCI aims to work on as many working Orics as possible, it may not be able to work on all systems. We strive to maintain compatibility with all working Oric systems.

### Connecting LOCI with Oric, and other USB devices

![LOCI rear view of USB-C port](https://github.com/sodiumlb/loci-hardware/blob/main/docs/images/loci_usbc_illustration.jpg)
![LOCI front view of EXP port](https://github.com/sodiumlb/loci-hardware/blob/main/docs/images/loci_exp_illustration.jpg)
LOCI comes with two physical user connectors: a 34p IDC connector for connecting to the Oric expansion port, and a USB-C port for connecting USB devices. The USB-C port functions as a USB Hub for the Oric, and is not intended for connecting to other USB host devices, such as computers, laptops, etc. The USB-C port can be used with, for example a USB thumb drive, or it may be used with an additional powered USB Hub in order to provide multiple USB devices to the Oric, for example with multiple thumb drives, a mouse, a USB-Wifi adapter, etc.

### Buttons

![LOCI top view of buttons](https://github.com/sodiumlb/loci-hardware/blob/main/docs/images/loci_top_illustration.jpg)
The LOCI board and the standard case expose three buttons:
1. Action - a software defined button for the user to interact with LOCI. This is the red or white button on the case, depending on style.
2. Reset - a hardware reset button for the Oric and LOCI. This is the black button.
3. Firmware - this hidden button is for upgrading the LOCI firmware.

---

## Providing Power to LOCI
LOCI uses integrated power and does not have an independent power source, so it must be powered by either the Oric expansion port, or by the USB-C port.

> To power LOCI over USB-C, care must be taken to power up the USB side before powering up Oric.

When LOCI is provided power by the Oric expansion port, LOCI's USB-C port is also powered by Oric. 

In this case, avoid using power-hungry USB devices, as it may cause overheating and damage to the Oric power regulator.

The original Oric power adapter is only rated for powering the 600mA used by Oric itself. It may not work with LOCI or any other expansion device needing more than maybe 50mA. 

A modern -9V/1A-rated power adapter is recommended for powering an Oric with LOCI intended for use with a few reasonable USB devices powered by the Oric BUS Expansion port. 

When a USB Hub is connected to LOCI's USB-C port, LOCI will draw additional power power - it is therefore important to use a powered USB Hub with LOCI.  When LOCI is powered over the USB-C port (e.g with a powered USB hub), it will digitally disconnect power to the Oric Expansion port for safety reasons. This means Oric will not be powered from the LOCI/USB Hub, and therefore always needs its own power supply. In this case the original Oric power adaptor should work fine.

## Connecting to Oric
LOCI connects to the Oric BUS Expansion port with a straight 34p IDC cable. A short cable is highly recommended for best stability. Take care matching pin 1 on LOCI to pin 1 on the Oric.

## Connecting USB devices
LOCI exposes one USB-C connector with USB 2.0 Full Speed host mode, intended primarily to connect USB storage devices such as thumb drives, containing the Users .TAP and .DSK files, which will be accessible to the Oric. To connect more than one USB device to Oric/LOCI, a small, powered USB hub may be used.

> USB storage device filesystem format must be FAT/exFAT and a version supported by [FatFS](http://elm-chan.org/fsw/ff/)

> Power Use by USB devices differs greatly. Be careful when powering LOCI and USB devices over the Oric expansion port.

> Most modern multi-port USB hubs tested do not work with USB 2.0 hosts. Older/simpler hubs tend to work best.

Some additional verified-working and non-working USB devices are recorded on [LOCI USB device status](https://github.com/sodiumlb/loci-hardware/wiki/USB-device-status)

## Operational model
When LOCI is powered on, it is in a passive mode in which the Oric computer is not affected or controlled by LOCI. The Orics internal BASIC ROM should boot, and classic physical tape-loading should be used.

Pushing the LOCI Action button once will boot the Oric into the LOCI UI (User Interface), putting Oric under control of LOCI. 

When the user exits the LOCI UI, LOCI will be actively managing the memory map, ROMs and emulated devices for the Oric, as configured. 

Pushing the LOCI Action button while an Oric application is running will suspend the application (if possible) and display the LOCI UI with the option to resume the suspended application.  

---

## Using the LOCI UI
![LOCI UI main UI](https://github.com/sodiumlb/loci-hardware/blob/main/docs/images/loci_rom_main_ui.jpg)

The LOCI UI allows for the configuration of the LOCI emulation functions by keyboard navigation.
Basic keyboard navigation:
| Key | Action |
|:----|:-------|
| Arrows up/down | Move between menu items |
| Space | Select file or toggle current menu item |
| Esc   | Exit current popup, or boot if at the top menu |

Top menu keyboard short-cuts
| Key | Action |
|:----|:-------|
| A B C D | Navigate to virtual floppy drive ABCD |
| T    | Navigate to virual tape drive |
| K    | Navigate to tape counter |
| M    | Navigate to mouse on/off |
| O    | Navigate to ROM select |  
| R    | Navigate to RV1 adjust |
| + -  | Increase/decrease value (when RV1 hightlighted) | 
| S    | Auto-tune physical interface timing (tior) |
| Return| Return to suspended application if possible |


File navigator keyboard short-cuts
| Key | Action |
|:----|:-------|
| Arrows left/right | Navigate to next directory listing page (if possible) |
| F   | Navigate to filter |
| I   | Install highligthed file to internal flash (if navigating on USB device) |
| Del | Delete hightlighted file from internal flash (if navigating on internal flash ) |


### LOCI Firmware Update
LOCI Firmware is provided as a .UF2 file. No special tools or software are needed to update the LOCI Firmware - connect LOCI to a computer, and drag the .UF2 file to the LOCI USB storage device:
1. Disconnect LOCI from Oric and USB devices
2. Connect the USB-C cable to the computer first
3. Hold down the LOCI Firmware button
4. Connect LOCI to the USB-C cable
5. Release the LOCI Firmware button
The LOCI LED should be off
6. LOCI shows as a USB storage device on the computer. Mount it with your operating system if necessary.
7. On the computer, copy the .UF2 file to the mounted storage device
When the LOCI LED is on, the process is completed successfuly
8. Disconnect the cable, re-connect LOCI to the Oric

> **Note** User Files cannot be installed through the virtual USB storage device, as above for the LOCI Firmware update. To copy User Files to internal flash from external USB-C storage devices, the LOCI UI must be used.

### LOCI ROM Update 

LOCI provides the ability to replace the Oric ROM, and in fact relies on this ability to 'patch' the original Oric ROM with routines allowing LOCI device support, and to provide the LOCI UI for configuration purposes.  The firmware contains an embedded LOCI-Oric ROM, with the necessary modifications to the Oric ROM.

The official firmware releases embed the patched LOCI-Oric ROM, and also include Mike Brown's Oric Diagnostic ROM, which is very useful for repairing Oric hardware.  

Embedded ROMs can be replaced with other ROM files on a connected USB storage device, or they may be installed in the internal LOCI Flash. The LOCI-Oric ROM for configuring LOCI comes in an RP6502 format file and no special tools or software is needed to install it. It can be upgraded independently from the main LOCI Firmware, as updates occur.

### ROM priorities
When the user presses the LOCI Action button, LOCI will look for the ROM in a specific order in the following files:
1. "locirom.rp6502" on a USB storage device
2. "LOCIROM" on the internal flash storage
3. Embedded in the firmware

This means to run an additional ROM, the new ROM file only needs to be copied to the USB storage device connected to LOCI.

> Due to this ROM search order, wait 3-5 seconds after power on before pressing the LOCI Action button. If the LOCI Action button is pressed before the USB media has been detected and mounted, the system will default to the LOCI ROM installed on internal flash or embedded in the firmware.

> No version check is done. Remove USB or LOCI Flash ROMs if you want to run a different version.