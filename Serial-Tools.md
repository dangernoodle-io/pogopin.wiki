## serial_list
List available serial ports. Returns JSON array of {port, description, usb_vid, usb_pid, usb_serial} objects.

```
serial_list(usb_only?)
```

- **usb_only** — Only list USB ports (default false)

## serial_start
Start reading from a serial port into a ring buffer. Must be called before serial_read, serial_write, or flash_external. Use serial_status to check state.

```
serial_start(port, baud?, buffer_size?, auto_reset?)
```

- **port** — Serial port name (e.g., /dev/ttyUSB0 or COM3) [required]
- **baud** — Baud rate (default 115200)
- **buffer_size** — Ring buffer size in lines (default 1000)
- **auto_reset** — Auto-reset USB CDC devices after start for immediate output (default true)

## serial_read
Read buffered lines from a monitored serial port. Returns most recent lines (default 50). Use pattern to filter with regex. Use clear=true to drain the buffer after reading.

```
serial_read(port?, lines?, pattern?, clear?)
```

- **port** — Port name (optional if only one port open)
- **lines** — Number of lines to read (default 50)
- **pattern** — Regex pattern to filter output lines
- **clear** — Clear buffer after reading (default false)

## serial_write
Write data to a monitored serial port. Appends \\n by default; set raw=true to send exact bytes. Port must be started with serial_start.

```
serial_write(port?, data, raw?)
```

- **port** — Port name (optional if only one port open)
- **data** — Data to write [required]
- **raw** — Skip appending newline (default false)

## serial_stop
Stop serial monitoring and release the port. Required before manual port access outside MCP.

```
serial_stop(port?)
```

- **port** — Port name (optional if only one port open)

## serial_status
Return serial port status. Returns JSON with running, port, baud, buffer_lines, reconnecting, last_error. Omit port to get all ports.

```
serial_status(port?)
```

- **port** — Port name (optional; returns all ports if not specified)

## flash_external
Run a flash/build command while managing serial lifecycle (stop → exec → restart → capture boot output). Use for platformio, make, esptool.py, or any build+flash workflow. By default runs the command directly (no shell); set shell=true for &&, pipes, or globs. Set cwd for commands that need a working directory (e.g., make). For native ESP flashing without external tools, use esp_flash instead.

```
flash_external(command, port?, args?, output_lines?, output_filter?, shell?, cwd?)
```

- **command** — Flash command to run [required]
- **port** — Port name (optional if only one port open)
- **args** — Command arguments
- **output_lines** — Limit command output to last N lines (0 = unlimited)
- **output_filter** — Regex pattern to filter command output lines
- **shell** — Run command via sh -c (enables &&, pipes, globs; args ignored)
- **cwd** — Working directory for the command
