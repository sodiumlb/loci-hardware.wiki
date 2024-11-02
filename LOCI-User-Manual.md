_LOCI - Lovely Oric Computer Interface_

This manual covers the general use of LOCI based on hardware Rev 1.3, firmware v0.1.28 and ROM v0.1.22

## Device overview
LOCI is an expansion device for Oric computers and primarily provides ROM and storage emulation of floppy and cassette devices. Secondarily features are device expansion over USB for simple HID (e.g. mouse, keyboard, game controllers) and CDC (serial, serial modem) devices.

### Features
So far LOCI has
* Microdrive emulation (WD179x FDC) - emulates four floppy drives for read and write of Oric DSK files
* Cassette (tape drive) emulation - reads TAP files at bits and bytes level by patching of Basic 1.0 and 1.1 ROM tape routines
* ROM emulation - virutally replace Oric ROM. LOCI ROM, Oric Basic1.0 Oric Basic1.1 and Mike Brown's diagnostic ROM supported.
* Internal storage - 15MB of internal flash storage for user files
* USB storage - access USB storage devices like thumb drives for using or transferring files
* ACIA emulation - exposes USB CDC modem devices like [PicoWifiModemUSB](https://github.com/sodiumlb/PicoWiFiModemUSB) as ACIA serial port
* HID access - USB mouse and other HID devices can be accessed from Oric (new APIs, not emulated)
* Timing tuning - adjustments for the physical interface between LOCI and Oric (like RV1)


### Compatibility
Oric computers known to work with LOCI
* Oric-1 48k
* Atmos
* Nova 64
* Oric-1 16k (no DSK emulation)

Oric computers that should work with LOCI but lack testing
* Pravetz 8D

Oric computers not supported
* Telestrat
* Dual ROM chip Oric-1
* Orics with EPROMs that do not support the ROMDIS signal

> Oric computers are famously quirky and individually temperamental. While LOCI aims to work on many, it may not be able to work all.

### Connections

![LOCI rear view of USB-C port](https://github.com/sodiumlb/loci-hardware/blob/main/docs/images/loci_usbc_illustration.jpg)
![LOCI front view of EXP port](https://github.com/sodiumlb/loci-hardware/blob/main/docs/images/loci_exp_illustration.jpg)
LOCI comes with two physical user connectors: one 34p IDC connector for connecting to the Oric expansion port, and one USB-C connector for connecting USB devices. LOCI is a USB host that can accept a subset of USB devices, but not connect directly to other USB masters, like computers, during normal operation.

### Buttons

![LOCI top view of buttons](https://github.com/sodiumlb/loci-hardware/blob/main/docs/images/loci_top_illustration.jpg)
The board and the standard case exposes three buttons
1. Action - a software defined button for the user to interact with LOCI. This is the red or white button on the case, depending on style.
2. Reset - a hardware reset button for the Oric. It does not directly interact with the LOCI firmware. This is the black button.
3. Firmware - this is for upgrading the MCU firmware. This is the “hidden” button on the case.

---

## Power
LOCI does not have a separate power connector, but instead uses the integrated power available in the user connectors. So it can be powered from either the Oric expansion port, or the USB-C port. 

> To power LOCI over USB-C, care must be taken to power up the USB side before powering up Oric.

When LOCI is powered over the Oric expansion port, the USB bus is also powered by Oric. In this case, avoid using power hungry USB devices like spinning HDDs as it may cause overheating and damage to the Oric power regulator.

The original Oric power adapter is only rated for powering the 600mA used by Oric itself. It may not work with LOCI or any other expansion device needing more than maybe 50mA. A modern -9V rated for 1A or more is recommended for powering an Oric with LOCI and a few reasonable USB devices when powered over the Oric expansion bus.

When LOCI is powered over the USB-C port (e.g by a powered USB hub), it will disconnect the power connection to the expansion port (and Oric) for safety reasons. This means Oric will not be powered from the USB bus but always needs its own power supply. In this case the original Oric power adaptor should work fine.

## Connecting to Oric
LOCI connects to the Oric Expansion port with a straight 34p IDC cable. A short cable is highly recommended for best stability. Take care matching pin 1 on LOCI to pin 1 on the Oric.

> Pravetz 8D connectors are upside-down compared to other Oric computers.

## Connecting USB devices
LOCI exposes one USB-C connector with USB 2.0 Full Speed host mode for connecting external devices. Primary use is to connect USB storage devices like thumb drives with TAP and DSK files for mapping into the tape and floppy emulation of LOCI. To connect more than one USB device, a small USB hub may be used.

> USB storage device file format must be FAT/exFAT and a version supported by [FatFS](http://elm-chan.org/fsw/ff/)

> Power use by USB devices vary greatly. Use care when powering LOCI and USB devices over the Oric expansion port.

> Most modern multi-port USB hubs tested do not work with USB 2.0 hosts. Older/simpler hubs tend to work best.

Some working and non-working USB devices are recorded on [LOCI USB device status](https://github.com/sodiumlb/loci-hardware/wiki/USB-device-status)

## Operational model
When LOCI is powered on, it is in a passive mode where the Oric computer is not affected or controlled by LOCI. The Oric native basic ROM should boot, and loading tapes etc should work over the classic physical connections.

Pushing the Action button once will boot the Oric into the LOCI ROM. After this point, Oric is under control of LOCI. 

When the user exits the LOCI ROM, LOCI will be actively managing the memory map, ROMs and emulated devices according to what has been configured. 

Pushing the action button again while an Oric application is running will suspend the application (if possible) and bring the LOCI ROM back again with the option to resume the suspeded application.  

---

## Using the LOCI ROM
![LOCI ROM main UI](https://github.com/sodiumlb/loci-hardware/blob/main/docs/images/loci_rom_main_ui.jpg)

The LOCI ROM allows for the configuration of the LOCI emulation functions by keyboard navigation.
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


### Firmware update
The firmware comes in a UF2 format file and no special tools or software is needed to install it. To update the LOCI firmware you need a computer and a USB cable to connect LOCI to the computer. It’s the same procedure as Rasberry Pi Pico updating.
1. Disconnect LOCI from Oric and USB devices
2. Connect the cable to the computer first
3. Hold down the Firmware button on LOCI
4. Connect LOCI to the cable
5. Release the Firmware button
The LOCI LED should not light up
6. LOCI shows as a USB storage device on the computer. Mount it if necessary.
7. On the computer, copy the UF2 file to the mounted storage device and wait
When the LOCI LED lights up, the process is complete and successful
8. Disconnect the cable

> **Note** No user files can be installed through the virtual USB storage device used for firmware update. To copy user files to internal flash, they need to be installed from USB storage devices while the LOCI ROM is running on an Oric.
 

### ROM update
The official firmware releases come with some key ROMs embedded in the firmware update: LOCI ROM and Mike Brown's diagnostic ROM. This means in most cases separate updates for the LOCI ROM is not needed. The embedded LOCI ROM can be superseeded by placeing a LOCI ROM file on a connected USB storage device or install in the internal flash.

The 6502 ROM for configuring LOCI comes in an RP6502 format file and no special tools or software is needed to install it. The firmware will look for the LOCI ROM in following files, in order, when the user presses the action button:
1. "locirom.rp6502" on a USB storage device
2. "LOCIROM" on the internal flash storage
3. Embedded in the firmware
This means to run the latest ROM, the new ROM file only needs to be copied to the USB storage device connected to LOCI.

> Due to this ROM search order, wait 3-5 seconds after power on before pressing the action button. If the action button is pressed before the USB media has been detected and mounted, the system will default to the LOCI ROM installed on internal flash or embedded in the firmware.

> No version check is done. Remove USB or internal flash LOCI ROMs if you want to run a newer LOCI ROM that is firmware embedded.
