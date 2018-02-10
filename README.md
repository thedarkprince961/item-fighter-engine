# item-fighter-engine

A simulation engine for managing item logic, fighter procedures, video capture, and cryptographic hardware interactions.

This repository contains the source code for a complex simulation engine designed to manage the interaction between item logic, fighter procedures, real-time video capture, and low-level cryptographic hardware interactions (such as TPM and CSR). It serves as a foundational system for simulating intricate fighter and item management scenarios.

## Features

*   **Item and Fighter Logic:** Manages the core logic for items and fighter procedures.
*   **Video Capture System:** Implements modules for real-time video capture and context management.
*   **Cryptographic Hardware Interaction:** Includes interfaces for interacting with cryptographic hardware features (TPM2, CSR).
*   **Server Communication:** Features components for network communication (TLS server).
*   **Mathematical Operations:** Core functions for mathematical calculations supporting the simulation.
*   **User Interface Elements:** Includes components for graphical output and dialog handling.

## Structure

The engine is built upon several interconnected modules focusing on specific domains:

*   **Item Management:** Logic related to item properties and weapon logic.
*   **Fighter Procedures:** System for managing fighter routines.
*   **Hardware Interfaces:** Modules for interacting with hardware security modules (e.g., `tpm2_linux.h`, `csr.h`).
*   **Data and Capture:** Mechanisms for video capture and data profiling.

## Setup and Compilation

This project is primarily composed of C source files and header definitions. Compilation requires a standard C compiler (like GCC) and potentially system headers for hardware interaction.

### Prerequisites

*   A C compiler (e.g., GCC)
*   Linux environment (implied by `tpm2_linux.h`)

### Compilation Steps (Example)

To compile the project, you will need to link all relevant source files.

```bash
# Compile source files into object files
gcc -c item_weapon_logic.c video_capture.c prof_profiling_data.c boxlite_demo.c fighter_procedures.c math_operations.c cursor_utils.c otr4_mldsa_ext.c -o *.o

# Link the object files into the final executable
gcc *.o -o item_fighter_engine
```