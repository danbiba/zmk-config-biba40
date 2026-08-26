# BIBA40 Build Guide

> **Official Assembly Instructions for the BIBA40 Keyboard**  
> Repository: [https://github.com/danbiba/zmk-config-biba40](https://github.com/danbiba/zmk-config-biba40)

---

## Introduction

The **BIBA40** is a compact, 48-key split ortholinear wireless keyboard powered by ZMK firmware and two microcontrollers.

This guide covers both:

* Building a BIBA40 kit
* Building a BIBA40 from self-sourced parts

The instructions include PCB fabrication, 3D printing, soldering, firmware flashing, testing, final assembly, and Bluetooth pairing.

![image1](images/Glamour_Shot.jpg)

> **Important:** Kit contents can vary. Compare your kit with the bill of materials before beginning. If your kit includes parts or instructions that differ from this guide, confirm which hardware revision you received before assembly.

---

## Safety

* Disconnect both batteries before soldering or performing continuity tests.
* Never solder directly to a LiPo battery.
* Never puncture, crush, sharply bend, or short a LiPo battery.
* Do not use a swollen, punctured, leaking, crushed, or unusually hot battery.
* Battery connector polarity is not universal. Verify the battery, cable, and PCB polarity before connecting power.
* Do not rely only on wire color or JST connector orientation.
* Wear eye protection and solder in a ventilated area.
* Flash and test both microcontrollers before permanently installing them.

---

## PCB Fabrication

### BIBA40 Kit

If your kit includes a left and right BIBA40 V2 PCB, inspect both boards before assembly.

Check for:

* Shipping damage
* Scratched traces
* Lifted pads
* Solder bridges
* Debris inside the controller and switch holes

### Custom Printed PCBs

If you are sourcing the parts yourself, use the current left and right V2 Gerber files in the **`kicad/Production`** folder.

The BIBA40 V2 PCBs were proudly manufactured and sponsored by [PCBWay](https://www.pcbway.com/). Their fabrication service produced reliable, high-quality boards and helped bring the BIBA40 project to life. The V2 boards were manufactured and delivered in under one week.

To manufacture your own:

1. Upload both V2 production archives to [PCBWay](https://www.pcbway.com/).
2. Make sure you order both the left and right PCBs.
3. Review the board specifications and Gerber preview before placing the order.
4. Do not accidentally use the files inside the **`kicad/Production/OLD`** folder.

![image2](images/PXL_20250418_230730889.jpg)

When the boards arrive:

1. Confirm that you received the correct left and right boards.
2. Inspect the boards for manufacturing or shipping damage.
3. Use a multimeter to confirm that the positive battery connection is not shorted to ground.
4. Dry-fit the controllers, switches, and cases before soldering.

---

## Bill of Materials (BOM)

### Electronics

* 2 × BIBA40 **V2** PCBs, one left and one right  
  Available from [Biba Keyboards](https://bibakeyboards.com/) or manufactured using the production files in `kicad/Production` through [PCBWay](https://www.pcbway.com/)
* 2 × Microcontrollers, such as **nice!nano v2** or a compatible **SuperMini nRF52840**, with matching headers  
  https://tinyurl.com/4uzn3k5p
* 48 × 1N4148W surface-mount diodes  
  https://tinyurl.com/u4n7be6v
* 48 × MX-style mechanical switches
* 2 × 3.7V 600mAh LiPo batteries with JST-PH 2-pin connectors, one per half  
  https://tinyurl.com/yckcn2nw
* 2 × JST-PH 2-pin to bare-wire cables for the battery connections  
  https://tinyurl.com/3m6w2ezd
* 2 × Power slide switches, one per half
* Insulated hookup wire for the power switches, approximately 4 inches per half
* Matching controller headers or sockets

Five-pin PCB-mount switches are recommended because the additional plastic legs help keep each switch aligned.

### Optional Mill-Max Parts

For an optional hot-swap-style build:

* 96 × compatible Mill-Max sockets, two per switch
* A socket-installation aid or spare switch for alignment

Confirm that the selected Mill-Max sockets fit both the BIBA40 PCB holes and the pins on your chosen switches before installing all 96 sockets.

Mill-Max sockets make the switches removable, but they are not the same as factory-installed Kailh hot-swap sockets.

### Case and Hardware

* 3D-printed components:

  * **Case ×2**, with one mirrored for the opposite half

    ![image3](images/Biba40_Case_v2.png)

  * **Battery Cover ×2**

    ![image3](images/Biba40_Battery_Cover_v2.png)

  * **PCB-Mounted Support Plate ×2**

    ![image3](images/Biba40_Alignment_Plate_v2.png)

* Heat-set threaded inserts: **2-56 × 4.0**  
  https://tinyurl.com/3tsjmrzd
* Machine screws sized to match the 2-56 inserts  
  https://tinyurl.com/4tx2c6br
* Rubber adhesive feet  
  https://tinyurl.com/4bz7kvkp
* Kapton or other electronics-safe heat-resistant tape  
  https://tinyurl.com/54bem9f9
* 48 compatible keycaps

### Tools

* Temperature-controlled soldering iron with a fine tip
* Electronics solder and flux
* Hot-air rework station, optional
* Heat-set insert tool or dedicated soldering-iron tip
* Fine tweezers
* Side cutters
* Wire stripper
* Precision screwdriver
* Multimeter with continuity and DC-voltage modes
* Isopropyl alcohol and a suitable brush for flux cleanup
* 3D printer and filament if printing the case yourself
* Eye protection

---

## Step 1: Inspect and Organize the Parts

1. Compare your kit or self-sourced parts with the bill of materials.
2. Identify the left and right PCBs.
3. Identify the left and right cases.
4. Label one microcontroller **Left** and the other **Right**.
5. Inspect the PCBs for damage, solder bridges, or blocked holes.
6. Dry-fit the controllers and their headers.
7. Dry-fit several switches.
8. Confirm that the power switches fit the case openings and move freely.
9. Confirm that each battery fits its compartment without being compressed.
10. Confirm that the battery leads reach their intended connections without stretching.

Do not connect the batteries yet.

---

## Step 2: 3D Print the Case

If your kit includes printed cases, skip to Step 3 after inspecting them.

1. Choose a filament and print settings suitable for the case.
2. Print the following:

   * Case ×2, with one mirrored for the opposite half
   * Battery Cover ×2
   * PCB-Mounted Support Plate ×2
3. Review any pre-sliced file before printing because it may contain printer-specific settings.
4. If the pre-sliced project pauses to capture the power switch during printing, confirm the switch orientation before continuing the print.
5. Make sure the installed switch moves freely.
6. Remove supports and strings without enlarging the screw holes or switch openings.
7. Test-fit the PCBs, support plates, batteries, battery covers, switches, screws, and inserts.

> **Tip:** Print a small calibration section first if you are unsure about the switch or heat-set insert tolerances.

---

## Step 3: Prepare the Cases

1. Heat-press the **2-56 × 4.0** threaded inserts into the mounting locations.

   ![image16](images/Threaded_insert_line_up.jpg)

2. Keep each insert vertical while pressing it into the plastic.
3. Stop when the insert reaches the intended depth. Do not force it below the mounting surface.
4. Allow the plastic to cool.

   ![image16](images/Threaded_insert_installed.jpg)

5. Test each insert with a matching screw.
6. Stop if an insert rotates or begins pulling out.
7. Apply rubber feet to clean, flat areas on the bottom of each case.

   ![image16](images/Rubber_feet_all.jpg)

8. Dry-fit the power switches.
9. If the switches were not captured during printing, secure them using the method intended by the case.
10. Avoid placing glue near the moving contacts or inside the switch.

Do not install the batteries permanently yet.

---

## Step 4: Flash the Microcontrollers

Flash and test the controllers before soldering them to the PCBs.

### Download the Firmware

The current firmware build produces:

* Left-half BIBA40 firmware
* Right-half BIBA40 firmware
* Settings-reset firmware

To download it:

1. Open the repository’s **Actions** tab.
2. Select the latest successful firmware build.
3. Download the firmware artifact.
4. Extract the downloaded file.
5. Look for UF2 files containing:

   * `biba40_left`
   * `biba40_right`
   * `settings_reset`

Exact filenames may change with ZMK updates. Match the files using the shield names instead of relying on an older exact filename.

### Flash the Left Controller

1. Connect the controller to the computer using a known data-capable USB cable.
2. Enter the bootloader.
3. On a nice!nano v2, quickly short **RST** and **GND** twice.
4. A removable bootloader drive should appear.
5. Copy the UF2 file containing `biba40_left` to the drive.
6. The drive should disconnect automatically when flashing finishes.
7. Label the controller **Left**.

### Flash the Right Controller

1. Connect the second controller by USB.
2. Enter its bootloader.
3. Copy the UF2 file containing `biba40_right` to the bootloader drive.
4. Wait for the drive to disconnect.
5. Label the controller **Right**.

Bootloader behavior may differ on a SuperMini nRF52840 or another compatible controller. Follow its manufacturer’s bootloader instructions.

Keep the settings-reset UF2 available for troubleshooting. It is not normal operating firmware. After using the settings-reset image, reflash the proper left or right firmware.

---

## Step 5: Install the Diodes

Each key requires one correctly oriented diode.

1. Locate the polarity marking on each diode footprint.
2. Locate the band marking on each 1N4148W diode.
3. Add flux to the diode pads.
4. Pre-tin one pad of each diode footprint.
5. Hold a diode with tweezers.
6. Reheat the pre-tinned pad and place the diode flat and centered.
7. Confirm that the diode band matches the orientation marked on the PCB.
8. Solder the second pad.
9. Reflow the first pad if necessary.
10. Repeat for all 48 diodes.
11. Inspect every diode under good lighting or magnification.
12. Clean excess flux if needed.

Use a multimeter to check for:

* Reversed diodes
* Open solder joints
* Solder bridges
* Shorts between power and ground

Correct any problems before continuing.

---

## Step 6: Install the Controller Headers

The BIBA40 uses soldered headers to mount each microcontroller.

1. Confirm the microcontroller orientation using the PCB labels and USB-port position.
2. Do not assume that both microcontrollers face the same direction.
3. Insert the header pins through the PCB.
4. Place the correctly oriented microcontroller onto the headers to keep both rows aligned.
5. Tack-solder one corner pin on each header row to the PCB.
6. Confirm that both header rows are straight and vertical.
7. Confirm that the microcontroller sits level and does not interfere with the case.
8. Remove the microcontroller from the headers.
9. Solder the remaining header pins to the PCB.
10. Inspect every joint for incomplete soldering or bridges.
11. Reinstall the microcontroller on the headers.
12. Confirm its orientation again.
13. Solder the microcontroller permanently to the headers.
14. Inspect all controller connections before continuing.

Do not connect a battery while soldering the headers or microcontroller.

---

## Step 7: Choose the Switch Installation Method

Choose either direct-solder installation or optional Mill-Max socket installation.

### Option A: Direct-Solder Switches

Direct soldering is the simplest installation method, but replacing a switch later will require desoldering.

1. Insert the switches through the PCB-mounted support plate and into the PCB.
2. Begin with the four corner switches.
3. Confirm that the plate is oriented correctly and that every switch is fully seated and square.
4. Solder one pin on each corner switch.
5. Check the plate and switch alignment again.
6. Solder the second pin on each corner switch.
7. Install the remaining switches in small groups.
8. After each group, confirm that every switch sits flush against the support plate and PCB.
9. Solder both pins of every switch.
10. Inspect all 96 switch-pin joints.

### Option B: Mill-Max Hot-Swap-Style Installation

1. Test one Mill-Max socket in the PCB before installing the full set.
2. Confirm that it fits the hole without excessive force.
3. Confirm that the selected switch pin fits the socket.
4. Confirm that the socket does not interfere with the case.
5. Insert one socket into each of the 96 switch-pin holes from the switch side.
6. Keep each socket flange flat against the PCB.
7. Use kapton tape to ensure the sockets don't move when you flip the PCB over.
8. Apply a small amount of solder to the outside of each socket from the rear of the PCB.
9. Do not allow solder to enter the socket opening.
10. Avoid prolonged heat, which can damage or loosen the PCB pad.
11. Inspect all 96 sockets.
12. Place the PCB-mounted support plate over the PCB in the correct orientation.
13. Insert each switch through the support plate and straight into its sockets while supporting the PCB from behind.
14. Stop if a switch does not enter easily.
15. Remove and straighten any bent switch pin instead of forcing it.
16. Confirm that every switch sits flush against the support plate and PCB.

---

## Step 8: Wire the Power Switches

Keep both batteries disconnected.

1. Use the multimeter’s continuity mode to determine which power-switch terminals connect in the **ON** position.
2. Cut two insulated wires for each half.
3. Strip and tin both ends of each wire.
4. Tin the selected power-switch terminals.
5. Solder two wires to each power switch.
6. Insulate exposed conductors if necessary.
7. Route the wires without sharp bends.
8. Leave enough length to reach the PCB without pulling on the switch.
9. Solder the other ends to the two **Switch** pads on the PCB.
10. Use Kapton tape for strain relief where needed.

A basic two-terminal power switch is not polarized.

---

## Step 9: Install the Battery Pigtails

Do not connect the batteries yet.

1. Locate the positive and negative battery pads on the PCB.
2. Check the JST pigtail polarity with a multimeter.
3. Check the polarity of the actual battery connector.
4. Confirm that the battery, pigtail, and PCB markings agree.
5. Solder the positive pigtail conductor to the PCB’s positive battery pad.
6. Solder the negative conductor to the PCB’s negative battery pad.
7. Inspect both joints.
8. Use continuity mode to confirm that positive and negative are not shorted.
9. Secure the cable with Kapton tape.
10. Route it away from controller pins, switch pins, screw holes, and case edges.

> **Important:** Red is normally positive and black is normally negative, but connector wiring can vary. Always verify polarity with a multimeter before connecting a battery.

---

## Step 10: Bench Test the PCBs

Test the assembled halves before placing them in the cases.

### Test the Left Half

1. Leave both batteries disconnected.
2. Connect the left half to the computer through USB.
3. Confirm that the left controller starts.
4. Open a keyboard-testing application.
5. Test all 24 switches on the left half.
6. Inspect and repair any key that does not register.

### Test the Right Half

The right half is a wireless peripheral and will not normally send keystrokes directly to the computer when connected by USB alone.

1. Disconnect USB and turn both halves off.
2. Reconfirm the polarity of both battery connections.
3. Connect one 3.7V 600mAh battery to each half.
4. Turn on the left half.
5. Turn on the right half.
6. Allow several seconds for the halves to connect.
7. Connect the left half to the computer through USB.
8. Open a keyboard-testing application.
9. Test all 24 switches on the right half through the connected left half.
10. Test all 48 keys together before final assembly.
11. Turn both halves off and disconnect the batteries before performing any soldering repairs.

For a non-working key, inspect:

* The switch pins
* Direct-solder joints or Mill-Max sockets
* Diode orientation
* Both diode solder joints
* Controller-header joints
* Nearby solder bridges

If no keys from the right half register, confirm that the left and right firmware images are installed on the correct controllers, then power-cycle both halves.

---

## Step 11: Test Battery Power

Test one half at a time.

1. Disconnect USB.
2. Turn the power switch off.
3. Check the battery voltage and polarity with a multimeter.
4. Reconfirm the PCB and pigtail polarity.
5. Connect one 3.7V 600mAh battery.
6. Turn the half on.
7. Confirm that the controller starts.
8. Turn the half off.
9. Disconnect the battery before fitting the PCB into the case.
10. Repeat for the other half.

If a controller, wire, connector, or battery becomes warm, turn off the keyboard and disconnect power immediately if it is safe to do so.

---

## Step 12: Final Assembly

1. Match each PCB with its correct case.
2. Install the power switch in its final position.
3. Confirm that the switch moves freely.
4. Place one **3.7V 600mAh battery** in each battery compartment.
5. Do not compress, fold, or sharply bend the battery.
6. Route the battery cable so the cover cannot pinch it.
7. Install the battery cover.

   ![image5](images/PXL_20251008_170046314.jpg)

   ![image5](images/PXL_20251008_170105912.jpg)

8. Connect the battery to the verified pigtail.
9. Use Kapton tape to organize and strain-relieve the wiring.
10. Keep all wires clear of screw holes, switch pins, controller pins, and case edges.
11. Carefully position the PCB and support plate in the correct case.
12. Align the support plate, PCB mounting holes, and threaded inserts.
13. Insert the screws through the support plate and PCB mounting points.
14. Start all screws before fully tightening any one screw.
15. Tighten the screws only until secure.
16. Do not overtighten screws into printed parts or heat-set inserts.
17. Install the keycaps.
18. Confirm that no switch or keycap binds against the case.
19. Repeat for the other half.

---

## Step 13: Power Up and Pair the Halves

1. Turn off any other BIBA40 halves nearby.
2. Turn on the **left half**.
3. Turn on the **right half**.
4. Allow several seconds for the halves to connect.
5. Test keys on both halves.

The left half is the central half in the current firmware configuration. Connect USB and ZMK Studio to the left controller during normal use.

---

## Step 14: Connect to a Device

1. Open the Bluetooth settings on your computer, tablet, or phone.
2. Look for a keyboard named **BIBA40**.
3. Select it and complete the pairing process.
4. Test keys on both halves.
5. Turn both halves off and back on.
6. Confirm that the keyboard reconnects automatically.

If pairing fails:

1. Turn both halves off.
2. Remove or forget BIBA40 in the host’s Bluetooth settings.
3. Turn on only the left and right halves being paired.
4. Clear or select the intended Bluetooth profile using the BIBA40 keymap.
5. Try pairing again.

---

## ZMK Studio

The current left-half firmware build supports [ZMK Studio](https://zmk.studio/).

1. Connect the left half to the computer through USB.
2. Open ZMK Studio in a supported browser.
3. Select the BIBA40.
4. Use the keymap’s **Studio Unlock** binding if prompted.
5. Make and save the supported keymap changes.

For changes that are not available through ZMK Studio:

1. Edit `config/biba40.keymap`.
2. Commit the updated keymap.
3. Allow GitHub Actions to compile new firmware.
4. Download the new firmware artifact.
5. Flash the appropriate left and right UF2 files.

The keymap can also be edited with [Nick Coutsos’s Keymap Editor](https://nickcoutsos.github.io/keymap-editor/).

---

## Troubleshooting

| Issue | Possible Cause | Solution |
| --- | --- | --- |
| **Microcontroller not detected** | Incorrect cable or controller not in bootloader mode | Use a known data-capable USB cable and enter the bootloader again |
| **Bootloader drive does not appear** | Reset sequence not recognized | On a nice!nano v2, quickly short **RST** to **GND** twice |
| **One key does not respond** | Bent switch pin, bad socket, reversed diode, or cold joint | Inspect the switch pins, sockets, diode orientation, and solder joints |
| **An entire row or column does not respond** | Header joint, trace, or controller connection problem | Inspect the controller orientation and header joints, then check the affected row or column |
| **One half has no power** | Battery polarity, switch wiring, or solder-joint problem | Turn it off and verify the battery, pigtail, switch continuity, and PCB connections |
| **Right-half keys do not work** | Incorrect firmware or split connection failure | Confirm the left and right firmware are installed on the correct controllers, then power-cycle both halves |
| **Bluetooth pairing fails** | Cached pairing information or wrong Bluetooth profile | Forget BIBA40 on the host, clear or select the intended profile, and pair again |
| **Bluetooth problems continue** | Stale saved settings | Flash the settings-reset image to each half, then reflash its normal firmware |
| **Keys produce the wrong characters** | Wrong layer or outdated keymap | Check the active layer and compare the firmware with `config/biba40.keymap` |
| **ZMK Studio cannot connect** | Connected to the wrong half or Studio is locked | Connect USB to the left half and use the Studio Unlock binding |
| **Controller or battery becomes hot** | Reversed polarity or electrical short | Turn off the keyboard, disconnect power if safe, and inspect all power connections |

> For advanced firmware troubleshooting, refer to the [ZMK documentation](https://zmk.dev/docs/).

---

## Final Checklist

* [ ] Left and right firmware are installed on the correct controllers
* [ ] All 48 keys register correctly
* [ ] All 48 diodes are oriented correctly
* [ ] No solder bridges or loose joints are visible
* [ ] Battery polarity was verified at every connection
* [ ] Each half uses one 3.7V 600mAh battery
* [ ] Neither battery is compressed or damaged
* [ ] Battery and switch wires are secured and strain-relieved
* [ ] Power switches work correctly
* [ ] Support plates and PCBs are securely mounted
* [ ] Screws are not overtightened
* [ ] Both halves communicate
* [ ] The host reconnects after a power cycle
* [ ] ZMK Studio or the selected keymap workflow operates correctly

For current BIBA40 kits, assembled keyboards, and availability, visit [bibakeyboards.com](https://bibakeyboards.com/).
