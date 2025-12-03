# Supported Xbox 360 Models and Motherboards

This page describes all Xbox 360 motherboard revisions and their relevance to QEMU360.
The goal is to provide a simple reference for understanding hardware differences that affect NAND structure, bootloaders, SMC behavior, and future emulation support.

---

## 1. Xenon (2005) (supported)

**Type:** Launch model  
**NAND Size:** 16 MB  
**Features:**
- No HDMI output
- First-generation SMC
- High RRoD failure rate
- Oldest bootloaders and fuse set

**Relevance to QEMU360:**
- Simple NAND layout  
- No split NAND or MMC  
- Good target for early emulation

---

## 2. Zephyr (2007)

**Type:** Revision of Xenon  
**NAND Size:** 16 MB  
**Features:**
- Adds HDMI
- Slightly revised GPU heatsink
- Similar architecture to Xenon

**Relevance to QEMU360:**
- Same basic structure as Xenon  
- Bootloaders and SMC slightly newer  

---

## 3. Falcon (2007–2008)

**Type:** Major revision  
**NAND Size:** 16 MB  
**Features:**
- 65 nm CPU (improved cooling)
- Less power consumption
- More reliable than Zephyr/Xenon

**Relevance to QEMU360:**
- Newer SMC behavior  
- Still simple NAND structure  
- Useful for broader testing once Xenon is stable  

---

## 4. Jasper (2008–2009)

**Type:** Most stable “fat” revision  
**NAND Size:** 16 MB or 256/512 MB (Big Block)  
**Features:**
- Very low failure rate
- Big Block NAND versions store system data differently

**Relevance to QEMU360:**
- Big Block NAND requires special handling  
- Bootloaders stored in different locations  
- Important for future compatibility  

---

## 5. Trinity (2010) (supported)

**Type:** First Slim model  
**NAND Size:** 16 MB  
**Features:**
- Large architectural changes
- New SMC
- New power rails and memory setup

**Relevance to QEMU360:**
- Requires new initialization paths  
- Boot process differs from Phat models  
- NAND layout is more modern  

---

## 6. Corona (2011–2015)

**Type:** Final revision  
**NAND Size:** 16 MB or MMC-based storage  
**Features:**
- Removes traditional NAND on some models (MMC)
- Most complex hardware revision
- Slim E models included

**Relevance to QEMU360:**
- MMC-based NAND requires separate parsing  
- Different bootloader layouts  
- Will require additional support due to storage differences  

---

# Summary Table

Model | HDMI | NAND Type | NAND Size | Notes
------|------|-----------|-----------|------
Xenon | No | Raw NAND | 16 MB | Launch hardware
Zephyr | Yes | Raw NAND | 16 MB | HDMI added
Falcon | Yes | Raw NAND | 16 MB | Lower power CPU
Jasper | Yes | Raw/Big Block | 16 MB or 256/512 MB | Very reliable, big block variants
Trinity | Yes | Raw NAND | 16 MB | First Slim
Corona | Yes | Raw NAND or MMC | 16 MB or MMC | Most complex revision

---