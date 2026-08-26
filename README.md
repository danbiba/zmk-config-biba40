# Biba40

## The BIBA40 is a compact, split, wireless keyboard powered by ZMK firmware and two microcontrollers.

![image16](images/PXL_20250408_155905966.jpg)
![image0](images/grey_and_purple_keycaps2.jpg)
![image13](images/PXL_20250227_221220365.PORTRAIT.ORIGINAL.jpg)
![image1](images/custom_pcb.jpg)
![image2](images/shield_and_switches.jpg)
![image2](images/PXL_20250418_230730889.jpg)

The BIBA40 is a 48-key, 40% split ortholinear wireless keyboard powered by ZMK. Each half uses its own microcontroller and 3.7V 600mAh LiPo battery.

The keyboard can be purchased as a kit or built from self-sourced parts using the PCB, case, and firmware files in this repository.

* Keyboard Maintainer: [Daniel Biba](https://github.com/danbiba)
* Hardware Supported: nice!nano v2 and pin-compatible SuperMini nRF52840 controllers
* Switch Support: MX-style switches, direct-solder or optional Mill-Max sockets
* Firmware: ZMK
* Hardware Availability: Kits, assembled keyboards, and 3D-printable files
* Current Products and Availability: https://bibakeyboards.com/

## Repository Contents

* `Build_Guide.md` — Complete kit and self-sourced assembly instructions
* `boards/shields/biba40/` — ZMK definitions for the left and right halves
* `config/` — Default keymap, firmware configuration, and layout information
* `build.yaml` — GitHub Actions firmware build configuration
* `kicad/` — KiCad PCB source and V2 production files
* `case/` — Printable V2 case, battery cover, nameplate, and legacy alignment plate files
* `keycaps/` — Keycap-generator project
* `images/` — Keyboard photos, build photos, renders, and keymap diagrams

## Keymap

### Default Layer

![image3](images/biba40_def.jpg)

### Lower Layer

![image4](images/biba40_lower.jpg)

### Raise Layer

![image5](images/biba40_raise.jpg)

### Adjust Layer

![image6](images/biba40_adjust.jpg)

### Function Layer

![image7](images/biba40_function.jpg)

## Setup

Clone or fork the repository located at:

https://github.com/danbiba/zmk-config-biba40

Compile the firmware using GitHub Actions. The current build configuration produces three firmware images:

* Left-half BIBA40 firmware
* Right-half BIBA40 firmware
* Settings-reset firmware

The exact filenames may change with ZMK updates. In the downloaded firmware artifact, look for files containing:

* `biba40_left`
* `biba40_right`
* `settings_reset`

Flash the left firmware to the left controller and the right firmware to the right controller.

The settings-reset image is used for troubleshooting. After flashing it, reflash the normal left or right firmware before using the keyboard.

## Bootloader

Enter the bootloader using one of the following methods:

* Use the bootloader key on the Lower layer for the left half
* Use the bootloader key on the Raise layer for the right half
* Quickly short `RST` and `GND` twice on a nice!nano v2

Bootloader behavior may differ on other controllers. Follow the controller manufacturer’s instructions when using a SuperMini nRF52840 or another pin-compatible controller.

## Editing the Keymap

The default keymap is stored in `config/biba40.keymap`.

* Edit the keymap file and compile new firmware using GitHub Actions
* Use ZMK Studio for supported runtime keymap changes: https://zmk.studio/
* Use the Keymap Editor by Nick Coutsos: https://nickcoutsos.github.io/keymap-editor/

The current firmware build enables ZMK Studio on the left half. Connect the left half by USB and use the Studio Unlock binding if prompted.

## Build Instructions

The build guide covers:

* Building from a BIBA40 kit
* Sourcing all required parts yourself
* Ordering and inspecting the PCBs
* Printing and preparing the cases
* Flashing the controllers
* Installing diodes and controller sockets
* Direct-solder switch assembly
* Optional Mill-Max socket assembly
* Wiring the power switches and 3.7V 600mAh batteries
* Testing, final assembly, Bluetooth pairing, and troubleshooting

[View the BIBA40 V2 Build Guide](Build_Guide.md)
