# Toolchain: inspecting ELF files

Course: `yocto-introduction-course/01-toolchain`

Test files: `hello` (aarch64 executable) and `libmessage.so` (aarch64 shared library).

## Notation

`(aarch64-linux-)?readelf` is a regex-style shorthand that covers two cases:

- `aarch64-linux-readelf <file>` for target binaries built with the cross toolchain.
- `readelf <file>` for host binaries (the prefix is dropped).

## 0. Setup

Add the toolchain binaries to `PATH` (run this from the toolchain `bin` directory):

```bash
export PATH="$PATH:$(pwd)"
```

Export compiled library's path for runtime:
```bash
export LD_LIBRARY_PATH = "$(pwd)"
```

## 1. ELF header

```bash
(aarch64-linux-)?readelf -h <file>
```

## 2. ELF segments (program headers)

```bash
(aarch64-linux-)?readelf -l <file>
```

Example:

```
dimenter:~/embedded-course/yocto-introduction-course/01-toolchain % aarch64-linux-readelf -l hello

Elf file type is DYN (Position-Independent Executable file)
Entry point 0x6c0
There are 9 program headers, starting at offset 64

Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  PHDR           0x0000000000000040 0x0000000000000040 0x0000000000000040
                 0x00000000000001f8 0x00000000000001f8  R      0x8
  INTERP         0x0000000000000238 0x0000000000000238 0x0000000000000238
                 0x000000000000001b 0x000000000000001b  R      0x1
      [Requesting program interpreter: /lib/ld-linux-aarch64.so.1]
  LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x00000000000008fc 0x00000000000008fc  R E    0x1000
  LOAD           0x0000000000000d60 0x0000000000001d60 0x0000000000001d60
                 0x00000000000002b0 0x00000000000002b8  RW     0x1000
  DYNAMIC        0x0000000000000d70 0x0000000000001d70 0x0000000000001d70
                 0x0000000000000220 0x0000000000000220  RW     0x8
  NOTE           0x00000000000008dc 0x00000000000008dc 0x00000000000008dc
                 0x0000000000000020 0x0000000000000020  R      0x4
  GNU_EH_FRAME   0x00000000000007f0 0x00000000000007f0 0x00000000000007f0
                 0x000000000000003c 0x000000000000003c  R      0x4
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000000 0x0000000000000000  RW     0x10
  GNU_RELRO      0x0000000000000d60 0x0000000000001d60 0x0000000000001d60
                 0x00000000000002a0 0x00000000000002a0  R      0x1

 Section to Segment mapping:
  Segment Sections...
   00
   01     .interp
   02     .interp .hash .gnu.hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn .rela.plt .init .plt .text .fini .rodata .eh_frame_hdr .eh_frame .note.ABI-tag
   03     .init_array .fini_array .dynamic .got .data .bss
   04     .dynamic
   05     .note.ABI-tag
   06     .eh_frame_hdr
   07
   08     .init_array .fini_array .dynamic .got
```

What to read from it:

| Segment | Meaning |
|---|---|
| `PHDR` | The program header table itself |
| `INTERP` | Dynamic loader path, here `/lib/ld-linux-aarch64.so.1` |
| `LOAD` (`R E`) | Code and read-only data (`.text`, `.rodata`, ...) |
| `LOAD` (`RW`) | Writable data (`.data`, `.got`, `.bss`, ...) |
| `DYNAMIC` | Dynamic linking info (`NEEDED` libs, symbol tables, relocations) |
| `NOTE` | Build and ABI notes |
| `GNU_EH_FRAME` | Exception unwinding table |
| `GNU_STACK` | Stack permissions. `RW` with no `E` means a non-executable stack |
| `GNU_RELRO` | Region made read-only after relocation |

- In the `RW` `LOAD` segment, `MemSiz` (`0x2b8`) is larger than `FileSiz` (`0x2b0`). The 8-byte difference is `.bss`, which takes memory at runtime but no space in the file.
- `Entry point 0x6c0` is a small address because the file is a PIE, so it is relocated at load time.

## 3. File metadata

```bash
file <file>
```

Executable:

```
dimenter:~/embedded-course/yocto-introduction-course/01-toolchain % file hello
hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, with debug_info, not stripped
```

Shared library:

```
dimenter:~/embedded-course/yocto-introduction-course/01-toolchain % file libmessage.so
libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, with debug_info, not stripped
```

Things to note:

- The executable is a `pie executable`, so it has an interpreter. The library is a plain `shared object` and has none.
- Both are `not stripped` and have `debug_info`, so symbols and debug data are still present.

## 4. Needed libraries (runtime dependencies)

```bash
(aarch64-linux-)?readelf -d <file> | grep NEEDED
```

```
dimenter:~/embedded-course/yocto-introduction-course/01-toolchain % aarch64-linux-readelf -d hello | grep NEEDED
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

`hello` needs `libmessage.so` and `libc.so.6` at runtime. Both must be on the target.

## 5. Symbols (functions, variables)

```bash
(aarch64-linux-)?readelf -s <file>
```

```
dimenter:~/embedded-course/yocto-introduction-course/01-toolchain % aarch64-linux-readelf -s hello | grep print
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
    82: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
```

- `UND` means undefined. `hello` calls `print_message` but does not define it, and the dynamic loader resolves it from `libmessage.so` at runtime.
- The symbol appears twice because it is in two symbol tables: `.dynsym` (entry 6) and `.symtab` (entry 82).

## Quick reference

| Goal | Command |
|---|---|
| ELF header | `(aarch64-linux-)?readelf -h <file>` |
| Segments | `(aarch64-linux-)?readelf -l <file>` |
| File type, arch, linking | `file <file>` |
| Needed libs | `(aarch64-linux-)?readelf -d <file> \| grep NEEDED` |
| Symbols | `(aarch64-linux-)?readelf -s <file>` |
