\# Changelog / Modifications



\[English](./CHANGES\_EN.md) | \[Русский](./CHANGES.md)



This project (\*\*MicroFlops-BDI-ZX\*\*) is a hardware modification of the open-source \[OpenFlops](https://github.com) project (by SukkoPera), distributed under the \*\*CERN Open Hardware Licence v1.2\*\*.



In compliance with Section 3.4.b of the CERN OHL v1.2 license, below is the list of key modifications made to the original design:



\## Hardware Modifications



1\. \*\*Compact Form Factor:\*\*

&#x20;  \* The PCB was completely re-routed in \*\*KiCad\*\* to achieve minimal dimensions.

&#x20;  \* The board layout is adapted for direct slot-in connection to a Beta Disk Interface (BDI) floppy drive controller without a ribbon cable.



2\. \*\*Two IDC-34 Connector Revisions:\*\*

&#x20;  \* \*\*BDI Aurora / PentoGraf Version (`FDD-L2-PG`):\*\* uses a right-angle (90°) IDC-34 connector to mount the board parallel to the main PCB (mezzanine style).

&#x20;  \* \*\*Straight Version (`FDD-C1-CM`):\*\* uses a straight (180°, edge) IDC-34 connector for inline mounting.



3\. \*\*Modified Power Supply Scheme:\*\*

&#x20;  \* Removed the separate 4-pin Berg / floppy power connector.

&#x20;  \* The \*\*+5V\*\* power rail is routed directly to \*\*Pin 2\*\* of the IDC-34 connector.

&#x20;  \* The signal trace from the microcontroller to Pin 2 has been disconnected to prevent power conflicts.



4\. \*\*Peripherals and Controls:\*\*

&#x20;  \* Added native support and pinout for a \*\*128×64 OLED display\*\* via the I2C bus.

&#x20;  \* Replaced individual navigation buttons with a mechanical \*\*rotary encoder\*\* with an integrated push button.



\## Software / Configuration



\* Included a pre-configured `FF.CFG` file for \*\*FlashFloppy\*\* firmware, tailored for the `oled-128x64` display, rotary encoder (`rotary = quarter`), and disabled Pin 2 (`pin02 = nc`).



