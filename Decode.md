## decode_backtrace
Decode an ESP-IDF xtensa or riscv32 panic backtrace against an ELF file. Provide panic_text OR panic_file (one required) plus elf_path.

```
decode_backtrace(elf_path, panic_text?, panic_file?)
```

- **elf_path** — Path to the ELF file [required]
- **panic_text** — Inline panic text
- **panic_file** — Path to a file containing panic text

**One required**: Either panic_text or panic_file, not both.

Returns decoded backtrace with resolved symbol names, function offsets, and source file locations.

Supported architectures: Xtensa (ESP32, ESP32-S2, ESP32-S3), RISC-V (ESP32-C6, ESP32-H2).

## CLI Usage

```bash
breadboard decode --elf firmware.elf --input "panic text or file"
```

Example with panic file:
```bash
breadboard decode --elf build/firmware.elf --input panic_log.txt
```

Example with inline panic text:
```bash
breadboard decode --elf build/firmware.elf --input "Guru Meditation Error: Core 0 panic'ed..."
```
