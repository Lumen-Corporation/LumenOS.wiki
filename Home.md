Welcome to the LumenOS wiki!


LumenOS — Bare-Metal Developer Edition

LumenOS is an independent, 32-bit operating system for the x86 (IA-32) architecture, built completely from scratch (bare-metal) using C++ and GNU Assembly without relying on any standard or third-party libraries.

🎯 Architectural Concept & Core Objective

The fundamental philosophy and primary objective of LumenOS is its RAM-only architecture (In-Memory Operating System).
Unlike traditional operating systems, LumenOS is completely isolated from physical storage devices like hard drives (HDDs) or solid-state drives (SSDs). Every single component—from the kernel to user-generated data—is deployed and executed directly within the computer's volatile Random Access Memory (RAM):
• Absolute Volatility (Volatile Storage): The virtual file system (Ramdisk) is initialized inside RAM at boot time. Upon system shutdown or hardware restart, all created files are completely wiped from memory, ensuring an ultra-private, clean-slate state for every session.
• Maximum I/O Throughput: By bypassing physical disks, LumenOS completely eliminates standard storage I/O overhead. File read/write speeds are constrained solely by the physical bandwidth of the system's RAM bus.
• Isolation and Failure Resilience: The OS runs independently of the host machine’s physical disk health, filesystem type, or partition tables (MBR/GPT). This makes it an exceptionally safe environment for low-level diagnostics, hardware probing, and secure script execution.

🛠 Core Kernel Capabilities

Despite its highly optimized, monolithic kernel footprint, LumenOS delivers an interactive Command Line Interface (CLI) along with built-in script automation tools:

🧩 Integrated Developer Tools

• LumenScript Engine: A custom, lightweight interpreter for native scripting and automation. It features direct register operations for a virtual CPU (A, B, C), arithmetic commands (add), variable definitions (set), and stdout operations (print, show).
• Source Code Editor (code): A custom-designed Integrated Development Environment (IDE) evoking the classic text-mode aesthetic of Borland/Turbo C++. It features immediate compilation, buffer saving, and shell return mapped to the F2 key.
• GNU Nano v1.0 (nano): A standard, distraction-free text editor tailored for quick note-taking and configuration tweaks inside the Ramdisk.

💾 Low-Level System Components

• Ramdisk Filesystem: An in-memory file structure backed by clean shell commands for looking up directories (ls), wiping blocks (rm), and atomic file management (rename).
• CMOS RTC Clock (time): An animated, real-time clock utility that bypasses virtualization abstractions to query the motherboard's real-time clock registers directly.
• ACPI Power Management: Native hooks into x86 power buses. Supports poweroff (initiating a clean hardware shutdown or closing the QEMU window via ACPI) and reboot (triggering an immediate, pulse-driven hardware reset through the 8042/PS2 keyboard controller).
• Matrix Screensaver: A classic digital rain screensaver implementing non-blocking I/O polling, allowing users to return to the shell instantly via any keystroke.

⚙ Build & Toolchain Specifications

The project maintains a clean, minimalist code structure compiled directly into a Multiboot-compliant binary myos.bin before being packed into a bootable ISO image using GRUB rescue utilities:
1. boot.s — Written in GNU Assembly; configures the mandatory Multiboot structure for GRUB/QEMU, initializes protected mode, and allocates 16 KB for the kernel's execution stack.
2. kernel.cpp — The monolithic C++ kernel core, mapping text outputs directly to VGA video memory space (0xB8000).
3. linker.ld — A specialized linker script aligning raw binary sections along 4 KB page boundaries, ensuring the Multiboot header lands perfectly within the first megabyte of physical memory (0x100000).