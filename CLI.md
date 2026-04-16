## breadboard server

Start the MCP server (stdio mode).

```bash
breadboard server
```

Listens on stdin/stdout for MCP protocol messages. Register as an MCP server with Claude Code or other MCP clients.

## breadboard decode

Symbolize ESP-IDF panic backtraces using an ELF file.

```bash
breadboard decode --elf <path> --input <text-or-file>
```

- **--elf** — Path to the ELF firmware file [required]
- **--input** — Inline panic text or path to panic file [required]

Supported architectures: Xtensa (ESP32, ESP32-S2, ESP32-S3), RISC-V (ESP32-C6, ESP32-H2).

Outputs resolved backtrace with symbol names, function offsets, and source locations.
