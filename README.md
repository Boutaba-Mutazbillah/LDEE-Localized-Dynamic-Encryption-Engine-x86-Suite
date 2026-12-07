# ldee (localized dynamic encryption engine)

an in-place stream cipher written in x86 (32-bit) assembly for windows that runs silently in the background.

## how it works

the project uses two programs (`assistant.exe` and `engine.exe`) to modify files directly in-place without creating temporary copies or showing a console window.

- **`assistant.asm`:** monitors the `[Crypto_Zone]` folder using `_FindFirstFileA@8` and `_FindNextFileA@8`, builds file paths, and launches `engine.exe` hidden via `_WinExec@8` (`SW_HIDE`).
- **`engine.asm`:** reads chunks of up to 4096 bytes into memory, processes them using a rolling stream cipher with `ROR` and `XOR` operations, and writes them back to the exact same position using `_SetFilePointer@16`.
- **memory cleanup:** zeroes out the buffer using `rep stosd` and clears general-purpose registers before exiting.

## build and usage

assemble and link the binaries with `nasm` and `ld` (linking against `kernel32` and `user32`):

```bash
nasm -f win32 engine.asm -o engine.obj
ld -m i386pe engine.obj -o engine.exe -lkernel32

nasm -f win32 assistant.asm -o assistant.obj
ld -m i386pe assistant.obj -o assistant.exe -lkernel32 -luser32
```

1. place both executables in the same directory and run `assistant.exe` to generate the `[Crypto_Zone]` folder.
2. drop target files inside `[Crypto_Zone]` and run `assistant.exe` to encrypt them. running it again on the same files reverses the stream and decrypts them.
