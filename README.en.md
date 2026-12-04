# MicroFlops-BDI-ZX

> [English](README.en.md) | [Русский](README.md)

# OpenFlops Mini for "BDI Aurora" and "PentoGraf"

Compact hardware implementations of a floppy drive emulator (Gotek) based on the open-source [OpenFlops]([https://github.com](https://github.com/SukkoPera/OpenFlops) project.

The devices are specifically designed for direct slot-in connection to the [**BDI Aurora**](https://github.com/Alex-2-Graf/Leningrad2-BDI-TR-DOS) and [**BDI PentoGraf**](https://github.com/Alex-2-Graf/PentoGraf-BDI-TR-DOS) floppy drive controllers without using a ribbon cable, as well as other ZX-compatible Beta Disk Interfaces (such as [ZX-Spectrum-BDI-TR-DOS-interface]([https://github.com](https://github.com/Alex-2-Graf/ZX-Spectrum-BDI-TR-DOS-interface))).

![Overview of the devices](Images/MicroFlops-BDI-ZX.jpg)

## Key Features

* **Direct mounting (cable-free):** the board plugs directly into the floppy drive controller connector.
* **Bus-powered:** no separate power cable is required — **+5V is supplied directly via Pin 2** of the main connector.
* **Hardware base:** **STM32F105RBT6** microcontroller, an informative **OLED 128×64** (I2C) display, and a **rotary encoder** with a push button for convenient image navigation.

> ⚠️ **WARNING! Non-standard power pinout**
> **+5V power** is supplied to **Pin 2** of the IDC-34 connector!
> This board is intended **ONLY** for "BDI Aurora", "PentoGraf", and compatible controllers that supply +5V power to Pin 2. Connecting it to a standard PC or a classic ZX Spectrum (where Pin 2 is grounded or used as a signal line) will cause a short circuit and damage your hardware!

---

## Version Differences

Both versions are completely identical in schematics, firmware, and components, differing only in the type of IDC-34 connector installed to ensure proper board orientation inside the computer case:

### Version for BDI Aurora / PentoGraf (Right-Angle Connector)

Sits parallel to the main board as a second tier (mezzanine style).

[Schematic](Export/FDD-L2-PG/FDD-L2-PG.pdf) | [Assembly (iBOM)](Export/FDD-L2-PG/ibom.html) | [Gerber](Gerber/FDD-L2-PG/Gerber)

![](Images/FDD-L2-PG-PCB.png)  
  
![](Images/FDD-L2-PG-mont.png)  
  
![](Images/FDD-L2-PG.jpg)  

### Version with Straight (Edge) Connector

[Schematic](Export/FDD-C1-CM/FDD-C1-CM.pdf) | [Assembly (iBOM)](Export/FDD-C1-CM/ibom.html) | [Gerber](Gerber/FDD-C1-CM/Gerber)

![](Images/FDD-C1-CM-PCB.png)  
  
![](Images/FDD-C1-CM-mont.png)  
  
![](Images/FDD-C1-CM.jpg) 

It turned out that installing the straight (edge) version into BDI Aurora / PentoGraf is also quite convenient:

![Straight version installed in BDI Aurora/PentoGraf](Images/FDD-L2-PG-2.jpg)

---

## Assembly and Flashing

### 1. Manufacturing and Soldering

* Ready-to-order **Gerber archives** for PCB fabrication are located in the respective folders: [FDD-L2-PG](Gerber/FDD-L2-PG_Gerber.zip) and [FDD-C1-CM](FDD-C1-CM_Gerber.zip).
* The Bill of Materials (BOM) is available as an interactive HTML file (InteractiveHtmlBom) in each project folder (`ibom.html`).

### 2. Flashing the Microcontroller

The board runs the up-to-date **[FlashFloppy](https://github.com)** firmware.

1. Connect the board to your PC using an ST-Link programmer via the SWD header.
2. Firmware files are available in the [`Firmware`](./Firmware) folder (or from the official FlashFloppy releases).

### 3. FlashFloppy Configuration

For proper operation of the 128×64 OLED display, rotary encoder, and drive timings, copy the `FF.CFG` file from the [`Firmware`](./Firmware) folder to the root directory of your USB flash drive.

---

## Credits and License

* Original project: [OpenFlops](https://github.com) © SukkoPera (**CERN OHL v.1.2** license).
* Firmware: [FlashFloppy](https://github.com) by **Keir Fraser**.
* This modification (**MicroFlops-BDI-ZX**) is also distributed under the **CERN Open Hardware Licence v1.2** (see the [`LICENSE`](./LICENSE) file).
* All key changes relative to the base version are documented in [`CHANGES.md`](./CHANGES_EN.md).
* You are free to distribute, modify, and manufacture this device provided that attribution to **Alex-2-Graf** is preserved and any modified PCB source files are published under the same open license.
