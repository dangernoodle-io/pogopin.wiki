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
