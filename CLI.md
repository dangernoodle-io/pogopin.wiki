## pogo server

Start the MCP server (stdio mode).

```bash
pogo server
```

Listens on stdin/stdout for MCP protocol messages. Register as an MCP server with Claude Code or other MCP clients.

### Diagnostic profile

```bash
pogo server --diagnostic
# or
POGOPIN_DIAGNOSTIC=1 pogo server
```

Registers only read-class tools (observe-only: no writes, flashing, erase, or session start). Server-side enforced — a diagnostic client's `tools/list` never contains a write/destructive tool. Inert by default; omit the flag/env for the full tool surface.

## pogo decode

Symbolize ESP-IDF panic backtraces using an ELF file.

```bash
pogo decode --elf <path> --input <text-or-file>
```

- **--elf** — Path to the ELF firmware file [required]
- **--input** — Inline panic text or path to panic file [required]

Supported architectures: Xtensa (ESP32, ESP32-S2, ESP32-S3), RISC-V (ESP32-C6, ESP32-H2).

Outputs resolved backtrace with symbol names, function offsets, and source locations.

## pogo gpio

Read, drive, or sweep ESP GPIO pins over serial — no firmware required. Operates directly against the ROM/stub bootloader's memory-mapped GPIO registers while the chip is in download mode. By default the chip is left in download mode when the command exits (no reset); pass `--reset-after` to reboot into the app.

Persistent flags (all `gpio` subcommands):

- **--port** — Serial port [required]
- **--baud** — Baud rate (default 115200)
- **--reset-mode** — Reset mode: `auto` (default), `default`, `usb_jtag`, `no_reset`
- **--reset-after** — Reset the chip on exit, booting the app (default: leave the chip in download mode)

### pogo gpio read

```bash
pogo gpio read <pin> --port <port>
```

Reads the current level of a single GPIO pin.

### pogo gpio set

```bash
pogo gpio set <pin> <0|1> --port <port>
```

Drives a GPIO pin high (`1`) or low (`0`). Refuses to drive **reserved pins** (flash/PSRAM, strapping pins, UART0, USB-JTAG) unless `--include-reserved` is passed — this is a safety gate against bricking a board by driving a pin the chip needs for its own boot/flash path. Input-only or nonexistent pins are always refused, regardless of `--include-reserved`.

- **--include-reserved** — drive pins normally refused as reserved

### pogo gpio sweep

```bash
pogo gpio sweep [pins] --port <port>
```

Drives each pin in `[pins]` (a comma-separated list and/or ranges, e.g. `"4,16,17"` or `"0-21"`) in turn, dwelling on each polarity, over a single connection — useful for finding which pin drives an unlabeled LED without reflashing. `[pins]` is optional; with no pins given, sweeps every drivable (non-reserved) pin on the detected chip. Reserved pins are skipped (not refused) by default.

- **--dwell** — how long to hold each polarity before advancing (default 5s)
- **--both** — drive each pin both high and low (default true)
- **--include-reserved** — sweep pins normally skipped as reserved (flash/PSRAM, strapping, UART0, USB-JTAG, input-only)

## pogo statusline

Emit the serial-monitor status line for the current Claude Code session — intended for a `ccstatusline` custom-command segment or any statusline widget that shells out per render.

```bash
pogo statusline
```

Reads Claude Code's statusline stdin contract (JSON with `session_id`, `cwd`) and resolves the calling session's identity to filter the live-port view down to that session, checking in order:

1. `POGOPIN_SESSION_ID` env var (host-agnostic override)
2. `session_id` from the stdin JSON
3. `CLAUDE_CODE_SESSION_ID` env var
4. unresolved — renders nothing

Output format, one segment per live port owned by the resolved session, joined by ` | `:

```
serial: <port basename>@<baud> <mode> <lines>L
```

e.g. `serial: cu.usbserial-1420@115200 reader 42L`. With no live ports, the default mode prints `serial: idle`; other modes print nothing (see below). Fully fail-open — bad/empty stdin, an unresolved session, or a status-read error all render nothing (or idle text) rather than an error; the command always exits 0.

### Environment variables

- **POGOPIN_SESSION_ID** — overrides session-identity resolution (both the `statusline` consumer above and the `pogo server` producer); takes precedence over stdin `session_id` / `CLAUDE_CODE_SESSION_ID`.
- **POGOPIN_STATUS_DIR** — overrides the status directory pogo server/statusline read and write (`~/.cache/pogopin/status/` by default); checked live on every call, not just at process start.
- **POGOPIN_STATUSLINE_MODE** — visibility mode; unknown/empty values fall back to `always`.
  - **always** (default) — prints `serial: idle` when the session has no live ports; 45s staleness cutoff.
  - **ports-only** — same 45s staleness cutoff as `always`, but exits silently (no output at all) when there are no live ports, instead of `serial: idle`.
  - **fresh-only** — tighter 30s staleness cutoff; renders only ports updated within that window, exiting silently when none qualify.
