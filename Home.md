Embedded development MCP server. Serial monitoring, ESP-IDF programming, crash decode.

## Tools

### Serial
- [[Serial-Tools#serial_list]] — List available serial ports
- [[Serial-Tools#serial_start]] — Open port, start buffered monitoring
- [[Serial-Tools#serial_read]] — Read buffered serial output
- [[Serial-Tools#serial_write]] — Write data to port
- [[Serial-Tools#serial_stop]] — Close port
- [[Serial-Tools#serial_status]] — Port status (JSON)
- [[Serial-Tools#flash_external]] — Run external flash command with port lifecycle

### ESP
- [[ESP-Tools#esp_flash]] — Flash firmware (native Go flasher)
- [[ESP-Tools#esp_erase]] — Erase flash (whole chip or region)
- [[ESP-Tools#esp_info]] — Chip info and/or security info
- [[ESP-Tools#esp_register]] — Read/write 32-bit register
- [[ESP-Tools#esp_reset]] — Reset via bootloader
- [[ESP-Tools#esp_read_flash]] — Read flash bytes or MD5 hash
- [[ESP-Tools#esp_read_nvs]] — Read NVS entries
- [[ESP-Tools#esp_write_nvs]] — Full NVS partition replace
- [[ESP-Tools#esp_nvs_set]] — Set NVS keys (read-modify-write)
- [[ESP-Tools#esp_nvs_delete]] — Delete NVS key or namespace
- [[ESP-Tools#esp_gpio_read]] — Read a GPIO pin level via the bootloader
- [[ESP-Tools#esp_gpio_set]] — Drive a GPIO pin high/low
- [[ESP-Tools#esp_gpio_sweep]] — Sweep/dwell across candidate GPIOs

### Decode
- [[Decode#decode_backtrace]] — Symbolize xtensa/riscv32 panic frames

## Reference
- [[CLI]] — Subcommands (decode, server, gpio, statusline)
