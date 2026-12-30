# GlyphJet OS 0.6.8

**An independent retro operating system featuring 14 built-in games, an assembly language development workbench, and an accompanying programming ebook.**

Developed by Michael Mangine, GlyphJet OS is a retro computing project that combines operating system development, classic gaming, and assembly language programming into one package.

GlyphJet OS 0.6.8 includes a preconfigured UTM virtual machine, NASM Workbench, and the *Coding for GlyphJet 0.6.8* ebook, providing an environment for exploring low-level programming and retro computing.

## Features

- GlyphJet OS 0.6.8
- 14 built-in retro games
- Built-in keyboard controls
- 32-bit x86 virtual machine environment
- Preconfigured UTM virtual machine
- NASM assembly language development workbench
- Assembly source code editor
- Integrated assembler and build output
- Raw binary compilation support
- FAT16 data disk image
- Emulated Sound Blaster 16, AdLib, and PC speaker hardware
- Included programming ebook in PDF format
- Offline computing environment
- Apple Silicon Mac support through UTM emulation

## Screenshots

### GlyphJet OS 0.6.8
![GlyphJet OS](./glyphjet-os.png)

### Built-in File Manager
![File Manager](./file-manager.png)

### Z Warp
![Z Warp](./z-warp.png)

### Stackline
![Stackline](./stackline.png)



## 14 Built-in Games

GlyphJet OS 0.6.8 includes a collection of 14 games that bring classic computer gaming into an independent operating system environment.

The games feature built-in keyboard controls, allowing users to enjoy retro gaming without requiring an external gamepad or controller mapping utility.

Stackline is also included, with updated keyboard handling that ignores the Up Arrow during gameplay.

## NASM Workbench

NASM Workbench is an assembly language development utility included with GlyphJet OS 0.6.8.

It provides a graphical interface for writing, editing, and assembling NASM source code without having to perform every operation manually through a terminal.

### Workbench Features

- Assembly language source code editor
- Starter assembly program
- Open and save source files
- Integrated NASM assembler
- Custom NASM executable selection
- Build output and error reporting
- Raw binary output
- FEX1 executable format support
- Python and Tkinter graphical interface

The included Workbench also retains support for the FUN OS FEX1 application format.

### Installing NASM Workbench on macOS

Install NASM using Homebrew:

```bash
brew install nasm
```

Verify that Python and Tkinter are available:

```bash
python3 -m tkinter
```

Open the NASM-Workbench directory in Terminal and run:

```bash
python3 workbench.py
```

### Installing NASM Workbench on Linux

For Debian and Ubuntu:

```bash
sudo apt update
sudo apt install python3 python3-tk nasm
```

Launch the application:

```bash
python3 workbench.py
```

## Coding for GlyphJet 0.6.8 — Ebook

The included **Coding for GlyphJet 0.6.8** ebook accompanies GlyphJet OS and NASM Workbench.

Learn about GlyphJet OS, assembly language programming, and low-level software development.

**Author:** Michael Mangine  
**Format:** PDF  
**Version:** 0.6.8

### Read or Download the Ebook

📖 **[Click Here to Read Coding for GlyphJet 0.6.8](https://github.com/michaelmangine99-ctrl/GlyphJet-OS-0.6.8-NASM-Workbench-Coding-Ebook/blob/main/Coding-for-GlyphJet-0.6.8.pdf)**

📥 **[Download the PDF Ebook](https://github.com/michaelmangine99-ctrl/GlyphJet-OS-0.6.8-NASM-Workbench-Coding-Ebook/raw/refs/heads/main/Coding-for-GlyphJet-0.6.8.pdf)**

---

The ebook is included as part of the GlyphJet OS 0.6.8 project and is intended for retro computing enthusiasts, hobbyist programmers, and students interested in assembly language development.

## System Requirements

- Mac with Apple Silicon or another compatible Mac
- UTM virtualization and emulation software
- Python 3 for NASM Workbench
- Tkinter for the graphical development interface
- NASM assembler
- Keyboard

### Virtual Machine Configuration

| Component | Configuration |
|---|---|
| Architecture | x86 (i386) |
| Memory | 64 MB |
| CPU cores | 1 |
| Backend | QEMU |
| Storage | IDE disk images |
| Data storage | FAT16 |
| Audio hardware | Sound Blaster 16, AdLib, PC speaker |
| Game controls | Keyboard |

## Download and Installation

1. Download GlyphJet OS 0.6.8 from the repository or Releases section.
2. Extract the ZIP archive.
3. Download and install [UTM](https://mac.getutm.app/).
4. Locate `GlyphJet-OS-0.6.8-Keyboard-Only.utm`.
5. Double-click the UTM virtual machine.
6. Start the virtual machine.
7. Explore GlyphJet OS and its collection of 14 games.

An internet connection is not required for normal operating system use after installation.

## Repository Contents

```text
GlyphJet 0.6.8/
├── NASM-Workbench/
│   ├── README.md
│   ├── workbench.py
│   └── NASM-Workbench.zip
├── Coding-for-GlyphJet-0.6.8.pdf
└── GlyphJet-OS-0.6.8-Keyboard-Only.utm/
    ├── config.plist
    └── Data/
        ├── fat16.img
        └── glyphjet-os-disk.img
```

## What's Included in Version 0.6.8

- GlyphJet OS virtual machine
- Complete collection of 14 built-in games
- Keyboard-based gaming controls
- NASM Workbench development utility
- Assembly language development tools
- Coding for GlyphJet 0.6.8 programming ebook
- Preconfigured virtual audio hardware
- FAT16 data storage image

## Project Goals

GlyphJet OS was created to explore independent operating system development while preserving the simplicity and creativity of classic personal computing.

The project brings together:

- Retro computing
- Operating system development
- Assembly language programming
- Classic computer gaming
- Independent software development
- Computer programming education

GlyphJet OS is intended for retro computing enthusiasts, hobbyist programmers, students, and anyone interested in exploring software development at a lower level.

## Developer

**Michael Mangine**

Independent author and software developer.

## Acknowledgments

- NASM — Netwide Assembler
- UTM
- QEMU
- Python
- Tkinter
- The retro computing and independent operating system development communities

---

**GlyphJet OS 0.6.8 — Explore. Code. Create. Play.**

An independent operating system built for retro computing, programming, and gaming enthusiasts.
