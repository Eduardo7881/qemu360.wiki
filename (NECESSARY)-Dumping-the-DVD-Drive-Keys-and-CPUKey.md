# Dumping the DVD Drive Keys and CPUKey

This page explains how to extract the DVD Drive Key and CPUKey from an Xbox 360 console.
Both keys are required for QEMU360 cryptographic operations and accurate emulation.

Note:
This guide assumes the console is already capable of running homebrew such as XeLL Reloaded (RGH/JTAG environment).

---

## Requirements

- Modded Xbox 360 with XeLL Reloaded
- USB drive formatted as FAT32
- PC to read the dumped files

---

## 1. Booting Into XeLL Reloaded

1. Turn off the console.
2. Power it on using the Eject button.
3. Wait for XeLL Reloaded to load fully.

XeLL will print hardware information to the screen, including CPU fuses and keys.

---

## 2. Extracting the CPUKey

Look for a line on-screen similar to:

CPU Key: `1234567890ABCDEF1234567890ABCDEF`

XeLL will also save this automatically to the USB drive as:

`/cpukey.txt`

If no USB drive was connected, insert one while XeLL is running and XeLL will dump again.

---

## 3. Extracting the DVD Key

If supported, XeLL will also display:

DVD Key: `ABCDEF1234567890ABCDEF1234567890`

If XeLL does not show the DVD Key, use J-Runner or J-Runner with Extras.

Steps:
1. Load your NAND dump into J-Runner.
2. Paste the CPUKey if needed.
3. J-Runner will decrypt the KeyVault and show the DVD Key if available.

---

## 4. Automatic USB Dump (Recommended)

XeLL writes several files to the USB drive:

- `cpukey.txt`
- `fuses.txt`
- `keyvault.bin`

These are essential for cryptographic work and for console virtualization.

---

## 5. Validating the Keys

CPUKey must contain exactly 32 hexadecimal characters.

To validate using J-Runner:
1. Load the NAND dump.
2. Enter the CPUKey.
3. If the KeyVault decrypts, the key is correct.

---

## 6. Backing Up

Back up the following files:

- CPUKey
- DVD Key
- NAND dumps
- KeyVault
- Fuses

These are required for QEMU360 identity reconstruction and emulation.

---

## Summary

- Boot XeLL using the Eject button.
- Extract CPUKey (and possibly DVD Key).
- Use J-Runner if the DVD Key is missing.
- Always keep multiple secure backups.