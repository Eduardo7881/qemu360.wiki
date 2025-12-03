# How to Dump Xbox 360 NAND, Games, and Title Updates

This page explains how to legally dump your own Xbox 360 NAND, game discs, and Title Updates (TUs).  
All methods described here assume you are extracting data from hardware you personally own.

Using copyrighted material from third-party websites is not permitted.

---

# 1. Dumping Xbox 360 NAND

Dumping your NAND is necessary for:
- Obtaining bootloaders
- Preserving your console’s keys
- Emulation and research

## Requirements
- A compatible NAND flasher:
  - NAND-X
  - JR Programmer
  - LPT cable (not recommended due to speed)
- Soldering tools (if your model requires it)
- J-Runner or J-Runner with Extras

## Steps

1. Power off and unplug the Xbox 360.
2. Disassemble the console carefully.
3. Locate the NAND points according to your motherboard revision:
   - Xenon  
   - Zephyr  
   - Falcon  
   - Jasper  
   - Trinity  
   - Corona  
4. Solder the NAND flasher wires to the correct pads.
5. Connect the flasher to your PC.
6. Open **J-Runner**.
7. Select **Read NAND**.
8. Perform at least **2 reads** and ensure they match (J-Runner will verify).
9. Save the resulting `nanddump.bin`.

Make sure to store your NAND backups in a safe location.

---

# 2. Dumping Xbox 360 Game Discs

You can dump your own game discs using either:
- A flashed Xbox 360 DVD drive
- A standard PC DVD drive with specific firmware
- An RGH/JTAG console (ISO extraction)

## Method A: Using a Flashed Xbox 360 Drive

Requirements:
- A DVD drive flashed with **0800 firmware**

Steps:
1. Connect the flashed drive to your PC (SATA).
2. Use **Xbox Backup Creator** or **IsoTools**.
3. Insert the game disc.
4. Select **Read > Complete Backup**.
5. Save the resulting `.iso`.

## Method B: Using an RGH/JTAG Console

Requirements:
- File Manager (FSD, Aurora, or XeXMenu)
- FTP access or USB storage

Steps:
1. Insert the game disc into your RGH/JTAG console.
2. Launch **FSD**, **Aurora**, or **XeXMenu**.
3. Select “Copy DVD” or manually browse:
   ```
   DVD:\ 
   ```
4. Copy all files to:
   ```
   HDD:\Games\YourGame\
   ```
5. (Optional) Repack into ISO using **Iso2God** or **ExIso** if needed.

---

# 3. Dumping Title Updates (TUs)

Title Updates are stored on the console’s internal storage or HDD.

## Method (RGH/JTAG with File Manager)

1. Open **XeXMenu**, **Aurora**, or **FSD**.
2. Navigate to the TU folder:
   ```
   HDD1:\Content\0000000000000000\<TITLEID>\000B0000\
   ```
3. TUs will appear as:
   ```
   tu0000000_00000000
   ```
4. Copy them to a USB or extract via FTP.

## Method (Official Console)

If your console is not modified:
- Use the **Xbox 360 Content Manager** on PC via FTP if the console supports it.
- Or extract from an official HDD connected via a transfer cable.

---

# Useful Tools

| Tool | Purpose |
|------|---------|
| J-Runner | NAND dumping |
| NAND-X / JR Programmer | Hardware flasher |
| Iso2God | Convert extracted files to GOD format |
| Xbox Backup Creator | Dump ISO via 0800 drive |
| ExIso / ExIsoGUI | Extract Xbox disc images |
| Aurora / FSD | File manager for RGH/JTAG |
| XeXMenu | Quick file browser |

---

# Notes

- Always dump content from hardware you own.  
- Do not download copyrighted system files, games, or updates from external sites.  
- Store multiple backups of your NAND in different locations.  
- Make sure the game and TU files remain unmodified for accurate emulation testing.

---