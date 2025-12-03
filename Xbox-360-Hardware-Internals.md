# Xbox 360 Hardware Internals

This page documents the internal hardware structure of the Xbox 360 and how QEMU360 plans to emulate each component.  
It serves as a reference for developers contributing to low-level emulation and device modeling.

---

# 1. System Overview

The Xbox 360 architecture is built around three main components:

- **Xenon CPU** (Triple-core PowerPC)  
- **Xenos GPU** (ATI-based, unified shader architecture)  
- **Southbridge + SMC** (system management, I/O, security functions)

QEMU360 reconstructs these components using QEMU’s device model.

---

# 2. Southbridge (SB)

The Southbridge manages low-level hardware functionality:

- SATA controller
- USB host controllers
- Audio interface
- Network MAC
- System timers
- LPC bus

Implementation notes for QEMU360:
- Device mapping should follow official Xbox 360 memory layout.
- Some registers are still undocumented.
- State machine behavior may depend on SMC signals.

---

# 3. SMC (System Management Controller)

The SMC is a small microcontroller (8051/8052-based) that handles:

- Power sequencing
- Fan control
- IR input
- LED ring behavior
- Temperature monitoring
- DVD tray control
- Real-time clock

Emulation requirements:
- SMC must run its firmware (smc.bin).
- QEMU must emulate the communication bus between SMC and CPU.
- Power state transitions must match real hardware.

Current status:
- Partial design planned for QEMU360.
- Firmware loading not implemented yet.

---

# 4. Memory Map

Example of Xbox 360 memory regions:

- 0x00000000 – Bootloader
- 0x20000000 – MMIO devices
- 0x80000000 – Physical RAM
- Hypervisor regions
- GPU-specific MMIO registers

Note: Actual layout may vary depending on motherboard revision.

---

# 5. Hypervisor Layer

The Xbox 360 uses a custom hypervisor that controls:

- Security
- Memory permissions
- System calls
- Cryptography operations

QEMU360 considerations:
- Hypervisor must be partially stubbed for dashboard boot.
- Real HV crypto cannot be bypassed without proper keys.

---

# 6. Security Engine

The console includes multiple cryptographic modules:

- SHA and AES engines
- eFuse handling
- RSA validation
- Bootloader chain verification

QEMU360 currently relies on Xenia’s crypto routines.

Planned improvements:
- Replace stubs with hardware-accurate behaviors.
- Document key interaction points.

---

# 7. GPU Hardware

The Xbox 360's Xenos GPU features:

- Unified shader model
- Embedded DRAM (10MB)
- Command processor
- Tiling-based rasterization

Status:
- Not implemented.
- Requires significant reverse engineering.
- GPU MMIO definitions planned for `/hw/xbox360/xenos.c`.

---

# 8. Device Files in QEMU360

Important files inside the repository (does not include others, just the base):

```
/hw/xbox360/xbox360_smc.c
/hw/xbox360/xbox360_smc.h
/hw/xbox360/xbox360.c
/hw/xbox360/xbox360_gpu.c
/include/hw/xbox360/xbox360.h
/include/hw/xbox360/xbox360_gpu.h
```

These files define the skeleton for hardware modeling.

---

# 9. Development Notes

Future improvements:
- Implement SMC messaging protocol.
- Complete SB device interrupts.
- Create accurate memory maps.
- Add logging for hardware debugging.
- Allow external testers to load custom firmware.

---

# 10. Contribution Guide for This Page

If you plan to improve the emulation of any hardware component:

- Provide documentation sources when possible.
- Avoid copying copyrighted documents.
- Use QEMU’s coding conventions.
- Document all MMIO registers added.
- Keep stubs minimal and well-labeled.

---

This page will expand as the emulation advances.