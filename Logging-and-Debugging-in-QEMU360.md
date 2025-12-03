# Logging and Debugging in QEMU360

This page explains how to enable logging, trace memory and device accesses, and use the QEMU monitor when debugging the Xbox 360 machine model inside `qemu-system-ppc`.

---

## 1. Basic Logging

To start QEMU360 with basic debugging:

```bash
qemu-system-ppc \
  -machine xbox360 \
  -m 512 \
  -drive file=nand.bin,format=raw \
  -d guest_errors \
  -D logs/qemu360.log
```

This enables error-level logging and writes all output to `logs/qemu360.log`.

---

## 2. Debugging Flags (`-d`)

QEMU allows several logging categories via `-d`:

- guest_errors  
- unimp (unimplemented device accesses)  
- io (MMIO and port I/O)  
- int (interrupt activity)  
- cpu (CPU state transitions)  
- in_asm (instruction disassembly)  
- exec (execution trace)  
- mmu (page table and TLB tracing)

Example:

-d unimp,io,guest_errors

Verbose example (very large logs):

-d in_asm,exec,cpu,mmu,io

---

## 3. Log File Output (`-D`)

To write debug output to a file:

-D logs/debug.log

Example:

qemu-system-ppc \
  -machine xbox360 \
  -drive file=nand.bin,format=raw \
  -d unimp,io \
  -D logs/hardware.log

---

## 4. Accessing the QEMU Monitor

Use either:

- Press `Ctrl+Alt+2`
- Or run QEMU with: `-monitor stdio`

Useful monitor commands:

- info registers  
- info cpus  
- info tlb  
- info mtree (memory map)  
- info qtree (device tree)  
- info irq  
- xp <addr> (examine memory)  
- stop / cont (pause / resume)

Example:

info qtree

This confirms which devices are instantiated by the Xbox 360 machine model.

---

## 5. MMIO Debugging

To trace all device accesses (essential for SMC, Southbridge, etc.):

-d io

Example:

qemu-system-ppc \
  -machine xbox360 \
  -d io \
  -D logs/mmio.log

This shows all reads/writes along with their addresses and sizes.

---

## 6. Detecting Unimplemented Hardware

If the guest touches an address that has no implemented device, QEMU logs it when `-d unimp` is enabled.

Example log entry:

00000000fffe0200: readb unimplemented

This indicates which MMIO region still needs a handler.

---

## 7. CPU and Instruction Tracing

To trace executed PowerPC instructions:

-d in_asm

To trace execution flow:

-d exec

To trace CPU state changes:

-d cpu

Combined example:

qemu-system-ppc \
  -machine xbox360 \
  -d in_asm,exec,cpu \
  -D logs/cpu-trace.log

---

## 8. Memory and MMU Debugging

To trace TLB behavior and address translations:

-d mmu

Example:

qemu-system-ppc \
  -machine xbox360 \
  -d mmu \
  -D logs/mmu.log

---

## 9. Recommended Logging for Bootloaders

For analyzing CB/CD/CE/CF behavior, the following combination is recommended:

-d unimp,io,int,mmu,guest_errors \
-D logs/bootloader.log

This produces logs covering:

- device initialization  
- MMIO probing  
- interrupt handling  
- early CPU faults  
- unimplemented regions  

---

## Summary

QEMU360 debugging relies on:

- `-d` for enabling log categories  
- `-D` for directing logs to a file  
- QEMU monitor commands for interactive inspection  
- MMIO and unimplemented logging for hardware reverse-engineering  
- CPU, instruction, and MMU tracing for bootloader analysis