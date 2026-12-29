[![](https://dcbadge.vercel.app/api/server/3E8ca2dkcC)](https://discord.gg/3E8ca2dkcC)

# Nerdaxe Gaia
[![I built the Nerdaxe Gaia, watch the video on YouTube](doc/nerdaxe-gaia-video.jpg)](https://youtu.be/SqAlbMQXuqs)

▶ **[Watch the Nerdaxe Gaia video on YouTube](https://youtu.be/SqAlbMQXuqs)** (in Spanish)

🛒 **[Get an assembled Nerdaxe Gaia at Bitronics](https://bitronics.store/products/nerdaxe-gaia)**

Nerdaxe Gaia is the latest board of the Nerdaxe family: a single chip Bitcoin miner built around the **Bitmain BM1373** ASIC, controlled by the same **LilyGO T-Display-S3** board used in the NerdMiner project.

## About this project

Nerdaxe is designed and developed by **BitMaker** at **[Bitronics](https://bitronics.store)**, which funds the project. The schematic, the PCB layout, the prototypes, the testing and the production of every Nerdaxe board are BitMaker's work, done inside Bitronics, and the designs are published here for the community.

Nerdaxe was born to bring together the spirit of the [NerdMiner](https://github.com/BitMaker-hub/NerdMiner_v2), also created by BitMaker, and the open source ASIC mining of Bitaxe. Since the first board, the Nerdaxe Ultra (BM1366), the project has kept evolving and every new board has added new features: the Nerdaxe Gamma (BM1370), the Nerdaxe Gaia (BM1373) and the Nerdaxe Gaia Pro.

Nerdaxe started as a fork of Bitaxe and would not exist without the previous work of @skot, @benjamin-wilson and the Bitaxe developers. [Check the Bitaxe project](https://bitaxe.org)

Other variants of the family live in their own branches:
- **Nerdaxe Gamma**: 1,2 TH/s with a single BM1370. [Nerdaxe Gamma](https://github.com/BitMaker-hub/NerdAxe/tree/gamma-1%2C2Ths)
- **Nerdaxe Ultra**: 0,5 TH/s with a single BM1366. [Nerdaxe Ultra](https://github.com/BitMaker-hub/NerdAxe/tree/ultra-500Ghs)

<img src="doc/nerdaxe-gaia.png" alt="Nerdaxe Gaia" width="320">

## Features
- **Bitmain BM1373** SHA-256 ASIC, about **2,4 TH/s at ~30 W** (~12,5 J/TH)
- **TI TPS546D24A** PMBus buck regulator (up to 40 A) powers the ASIC core from the 12 V input, with voltage set by firmware
- **12 V DC input** through a 5,5 x 2,5 mm barrel jack
- On board 5 V rail for the fan and the controller, plus 1,2 V and 0,8 V rails for the ASIC
- **Microchip EMC2101** controls the 4-pin PWM fan, reads its tachometer and the ASIC temperature diode
- **LilyGO T-Display-S3** (ESP32-S3, WiFi) plugs into two 1x12 female headers
- Optional **Ethernet** with the [NerdHat](https://bitronics.store/products/nerdhat) add-on board, mounted between the Gaia and the T-Display-S3
- 4-layer PCB, 60,8 x 99,8 mm, 4 corner mounting holes (Ø3,0) and 4 heatsink holes (Ø3,2)

## What is in this branch
- `nerdaxe-gaia-rev1.2.kicad_pro`: the KiCad 9 project (rev1.2)
- `nerdaxe-gaia-rev1.2.kicad_sch` and its sheets (`power`, `bm1370`, `esp32`, `fan`): the schematic
- `nerdaxe-gaia-rev1.2.kicad_pcb`: the PCB layout
- `bitaxe.kicad_sym`, `bitaxe.pretty/` and `3d/`: the project libraries and 3D models
- `NerdaxeGaia-rev1.2-schematic.pdf`: the schematic in PDF, to read it without KiCad

Manufacturing outputs (Gerbers, drill files, BOM and pick & place files) are not part of this repository. Assembled boards are available at [bitronics.store](https://bitronics.store/products/nerdaxe-gaia).

## Software & Firmware
Nerdaxe Gaia runs the Nerd\*axe firmware maintained by @shufps (creator of the NerdQaxe), shared with other boards of the family.
Source code -> [ESP-Miner Nerd\*axe version](https://github.com/shufps/ESP-Miner-NerdQAxePlus)

Flash the latest firmware here:
- Online flasher: https://flasher.bitronics.store/ (recommended with Google Chrome)

## Power Supply Requirements
- 12 V DC power supply, 5 A recommended ([Nerdaxe Gaia PSU 12V/5A](https://bitronics.store/products/nerdaxe-gaia-psu-12v-5a))

## License
GPL-3.0, see [LICENSE](LICENSE).

Parts of this design derive from Bitaxe by Skot, originally released under the MIT License: see [LICENSE-MIT](LICENSE-MIT).
