# LDEE: Localized Dynamic Encryption Engine (x86 32-bit Assembly)

A decoupled, zero-footprint in-place stream cipher suite built in **x86 (32-bit) Assembly** for Windows. It operates silently in the background without console windows or temporary files.

## 1. Project Overview

**LDEE** implements an **In-Place Cryptography** workflow split across two standalone executables (`assistant.exe` and `engine.exe`). Instead of creating duplicate encrypted copies on disk, it reads file sectors into memory, transforms the bytes using register-level bitwise operations, and overwrites the exact original disk locations.

### Key Technical Features
* **In-Place Disk Modification:** Overwrites original file sectors directly via `_SetFilePointer@16`, avoiding leftover plaintext artifacts on disk.
* **Low-Cycle Bitwise Operations:** Replaces expensive division instructions (`DIV`) with single-cycle boundary checks and bitwise rotations (`ROR`).
* **Memory Purging & Stack Teardown:** Clears the internal 4096-byte buffer using `rep stosd` and wipes registers (`ESP`, `EBP`, general-purpose registers) before exiting.

## 2. Technical Breakdown: `assistant.asm`

`assistant.asm` acts as the directory monitor and process launcher:

* **Workspace Setup (`_CreateDirectoryA@8`):** Creates the `[Crypto_Zone]` target directory if it does not already exist.
* **Directory Traversal (`_FindFirstFileA@8` / `_FindNextFileA@8`):** Iterates through files inside `[Crypto_Zone]` using a 320-byte `WIN32_FIND_DATA` structure, skipping `.` and `..` entries.
* **Silent Execution (`_WinExec@8`):** Builds the command string `engine.exe [Crypto_Zone]\<filename>` in memory and launches `engine.exe` with `SW_HIDE` (`0`) so no console window appears.

## 3. Technical Breakdown: `engine.asm`

`engine.asm` performs the in-place stream transformation:

* **Direct Read/Write Access:** Opens the target file with `GENERIC_READ | GENERIC_WRITE` (`0xC0000000`) and reads chunks of up to 4096 bytes into `.bss`.
* **In-Place Overwrite:** After transforming the buffer, it rewinds the file pointer by the exact number of bytes read (`neg edi` with `FILE_CURRENT`) and writes the modified bytes back to the same offset.
* **Accumulative Rolling Stream Cipher:** Maintains a dynamic accumulator in `EDX`. For each byte, it adds the next byte of `secret_key`, rotates `DL` (`ror dl, 3`), and XORs the resulting keystream byte with the buffer data.

## 4. Buffer Wiping & Exit Routine

Upon completing file processing, `engine.asm` zeroes out its 4096-byte `.bss` buffer (`rep stosd`), clears `ESP`, `EBP`, and all general-purpose registers, and jumps to `0x00000000` (`jmp eax`) to terminate the thread immediately without leaving residual stack frames in memory.

## 5. Compilation & Usage

### Build Commands (NASM + MinGW `ld`)

**Assemble & Link `engine.exe`:**
```bash
nasm -f win32 engine.asm -o engine.obj
ld -m i386pe engine.obj -o engine.exe -lkernel32
```

**Assemble & Link `assistant.exe`:**
```bash
nasm -f win32 assistant.asm -o assistant.obj
ld -m i386pe assistant.obj -o assistant.exe -lkernel32 -luser32
```

### Usage
1. Place `assistant.exe` and `engine.exe` in the same directory.
2. Run `assistant.exe` once to generate the `[Crypto_Zone]` folder.
3. Place target files inside `[Crypto_Zone]` and run `assistant.exe` to encrypt them in-place. Running `assistant.exe` again on the encrypted files reverses the XOR stream and restores the original data.
