# QEMU360 Documentation

## 1. What is QEMU360?
QEMU360 is an experimental emulator for the Xbox 360 game console.
It is based on QEMU 8.x and incorporates parts of the Xenia project, particularly for cryptography and image handling.

QEMU360 aims to emulate:
- Xenon CPU (PowerPC-based)
- Bootloaders and system initialization
- Xbox 360 hardware layout
- Dashboard boot sequence
- Disc and HDD access

---

## 2. Development Goals

### Short-Term Goals
- Boot the Xbox 360 dashboard.
- Improve CPU and MMU accuracy.
- Create a stable development environment for testing.

### Long-Term Goals
- Improve GPU emulation.
- Achieve basic game boot compatibility.
- Provide a stable release (target: version 1.0.0 in March 2026).
- Increase accuracy and reliability of subsystem emulation.

---

## 3. Xbox 360 Boot Order

The Xbox 360 performs the following boot stages:

1. **1BL (ROM)**  
   Hardcoded in CPU ROM. Responsible for verifying and loading the next stage.

2. **2BL (CB)**  
   Performs CPU initialization and loads 3BL.

3. **3BL (CD)**  
   Expands the system image, performs cryptographic validation, loads 4BL.

4. **4BL (CE/CF)**  
   Launches the system kernel.

5. **System Kernel / Dashboard**  
   Final operating environment or game boot.

QEMU360 aims to emulate all stages at varying degrees of accuracy.

---

## 4. Architecture Overview

### CPU
- Based on the PowerPC Xenon triple-core architecture.
- Uses QEMU’s PPC TCG backend.

### GPU
- Experimental, not fully implemented.
- Documentation and behavior inferred from open-source research.

### I/O Devices
- HDD support planned.
- DVD/ISO loading partially supported.
- Peripheral emulation in early development.

---

## 5. Dependencies

QEMU360 depends on:
- QEMU 8.x core
- Portions of Xenia’s crypto utilities
- GLib
- Pixman
- Capstone
- SDL2 (optional)

---

## 6. Accuracy Status
Not fully estimated yet.  
Subsystems such as GPU and MMU remain incomplete.

---

## 7. Contributing
Contributions are welcome.  
Key directories:

```
/hw/xbox360
/include/hw/xbox360
```

Please follow QEMU coding conventions when submitting patches.

---

## 8. License
QEMU360 includes code licensed under:
- GPL-2.0
- LGPL-2.1
- Third-party code following their respective licenses

Full license text is available in the repository.
