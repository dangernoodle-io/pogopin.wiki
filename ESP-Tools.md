## esp_flash
Flash firmware to ESP chip using native Go flasher. images is an array of {path: string, offset: number} objects. Returns JSON with chip, flash_size, images_written, bytes_written, and new_port (if USB CDC re-enumerated). Captures boot_output (up to 100 lines) from managed ports after flash.

```
esp_flash(port, images, baud?, flash_baud?, reset_mode?, flash_mode?, flash_size?, chip_type?, boot_wait?)
```

- **port** — Serial port [required]
- **images** — Array of {path, offset} objects [required]
- **baud** — Connection baud rate (default 115200)
- **flash_baud** — Flash transfer baud rate (default 460800)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset
- **flash_mode** — Flash mode: dio, dout, qio, qout
- **flash_size** — Flash size: 1MB, 2MB, 4MB, 8MB, 16MB
- **chip_type** — Chip type: esp32, esp32s3, esp32c6, etc (default auto-detect)
- **boot_wait** — Seconds to wait for boot output after reset (default 2; 0 = skip)

## esp_erase
Erase flash on ESP chip. Omit offset to erase entire chip; provide offset+size for a region. Returns new_port if USB CDC re-enumerated. Captures boot_output after erase.

```
esp_erase(port, baud?, offset?, size?, reset_mode?, boot_wait?)
```

- **port** — Serial port [required]
- **baud** — Connection baud rate (default 115200)
- **offset** — Erase offset (optional; omit to erase entire chip)
- **size** — Erase size in bytes (required if offset is specified)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset
- **boot_wait** — Seconds to wait for boot output after reset (default 2; 0 = skip)

## esp_info
Get ESP device info. Returns chip info by default (chip_type, revision, flash_id, flash_size). Pass include=security for secure boot/flash encryption status, or include=chip,security for both.

```
esp_info(port, baud?, reset_mode?, include?)
```

- **port** — Serial port [required]
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset
- **include** — Info to return: chip (default), security, or chip,security

## esp_register
Read or write a 32-bit ESP register. Omit value to read; provide value to write. Returns {value: hex string} in both cases.

```
esp_register(port, address, value?, baud?, reset_mode?)
```

- **port** — Serial port [required]
- **address** — Register address [required]
- **value** — Value to write (omit to read)
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset

## esp_reset
Reset an ESP device via bootloader. Returns new_port if USB CDC re-enumerated. Captures boot_output after reset.

```
esp_reset(port, reset_mode?, boot_wait?)
```

- **port** — Serial port [required]
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset
- **boot_wait** — Seconds to wait for boot output after reset (default 2; 0 = skip)

## esp_read_flash
Read from ESP flash. Returns base64-encoded raw bytes by default, or MD5 hash if md5=true.

```
esp_read_flash(port, offset, size, baud?, reset_mode?, md5?)
```

- **port** — Serial port [required]
- **offset** — Flash offset [required]
- **size** — Size in bytes [required]
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset
- **md5** — Return MD5 hash instead of raw bytes (default false)

## esp_read_nvs
Read and parse NVS entries from ESP flash. Returns all key-value pairs; use namespace to filter.

```
esp_read_nvs(port, offset?, size?, namespace?, baud?, reset_mode?)
```

- **port** — Serial port [required]
- **offset** — NVS partition offset (default 0x9000)
- **size** — NVS partition size (default 0x6000)
- **namespace** — Filter by namespace
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset

## esp_write_nvs
Write NVS entries to ESP flash. REPLACES entire NVS partition. entries is an array of {namespace, key, type, value} objects.

```
esp_write_nvs(port, entries, offset?, size?, baud?, reset_mode?)
```

- **port** — Serial port [required]
- **entries** — Array of {namespace, key, type, value} objects [required]
- **offset** — NVS partition offset (default 0x9000)
- **size** — NVS partition size (default 0x6000)
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset

**Warning**: This operation is destructive and replaces the entire NVS partition. Always read and back up existing entries first if needed.

## esp_nvs_set
Set one or more NVS keys in a single read-modify-write cycle. entries is an array of {namespace, key, type, value} objects. type must be one of: u8, u16, u32, i8, i16, i32, string.

```
esp_nvs_set(port, entries, offset?, size?, baud?, reset_mode?)
```

- **port** — Serial port [required]
- **entries** — Array of {namespace, key, type, value} objects [required]
- **offset** — NVS partition offset (default 0x9000)
- **size** — NVS partition size (default 0x6000)
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset

## esp_nvs_delete
Delete an NVS key or namespace (read-modify-write). Omit key to delete entire namespace.

```
esp_nvs_delete(port, namespace, key?, offset?, size?, baud?, reset_mode?)
```

- **port** — Serial port [required]
- **namespace** — NVS namespace [required]
- **key** — Key to delete (omit to delete entire namespace)
- **offset** — NVS partition offset (default 0x9000)
- **size** — NVS partition size (default 0x6000)
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset

## esp_gpio_read
Read the current level of a single ESP GPIO pin directly against the ROM/stub bootloader's memory-mapped GPIO registers — no firmware needs to be running. Returns `{pin, level}`.

```
esp_gpio_read(port, pin, baud?, reset_mode?)
```

- **port** — Serial port [required]
- **pin** — GPIO pin number [required]
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset

## esp_gpio_set
Drive a single ESP GPIO pin high or low directly against the ROM/stub bootloader — no firmware needs to be running. `level` accepts true/false or 1/0. Refuses reserved pins (flash/PSRAM, strapping, UART0, USB-JTAG) by default — pass `include_reserved=true` to override. Always refuses input-only/nonexistent pins regardless of `include_reserved` (the underlying error is surfaced verbatim).

⚠️ Destructive — can drive flash/strap/UART pins; see the tool-risk table in the repo `CLAUDE.md` for the authoritative classification.

```
esp_gpio_set(port, pin, level, include_reserved?, baud?, reset_mode?)
```

- **port** — Serial port [required]
- **pin** — GPIO pin number [required]
- **level** — Level to drive: true/1 for high, false/0 for low [required]
- **include_reserved** — Drive pins normally refused as reserved (flash/PSRAM, strapping, UART0, USB-JTAG) (default false)
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset

## esp_gpio_sweep
Sweep a set of ESP GPIO pins over a single connection, driving each in turn and dwelling on each polarity — useful for finding which pin drives an unlabeled LED/relay without reflashing. `pins` is a comma-separated list and/or inclusive ranges (e.g. `"4,16,17"` or `"0-21"`); omit or empty to sweep every drivable (non-reserved) pin the detected chip exposes. Reserved pins (flash/PSRAM, strapping, UART0, USB-JTAG, input-only) are skipped by default — pass `include_reserved=true` to force them. Returns `{pins: [{pin, skipped, reason}]}`. Emits MCP progress notifications per pin.

⚠️ Destructive — can drive flash/strap/UART pins; see the tool-risk table in the repo `CLAUDE.md` for the authoritative classification.

```
esp_gpio_sweep(port, pins?, dwell?, both?, include_reserved?, baud?, reset_mode?)
```

- **port** — Serial port [required]
- **pins** — Comma-separated pin list and/or ranges, e.g. "4,16,17" or "0-21" (omit/empty for every drivable pin)
- **dwell** — Seconds to hold each polarity before advancing (default 5)
- **both** — Drive each pin both high and low (default true)
- **include_reserved** — Sweep pins normally skipped as reserved (flash/PSRAM, strapping, UART0, USB-JTAG, input-only) (default false)
- **baud** — Connection baud rate (default 115200)
- **reset_mode** — Reset mode: auto (default), default, usb_jtag, no_reset
