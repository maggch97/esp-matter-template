# Copilot Instructions

## Build

This is an ESP-IDF project using the ESP-IDF Component Manager. ESP-IDF v5.4.1 is required.

```bash
./idf.sh build              # full build
./idf.sh flash monitor      # flash to device and open serial monitor
./idf.sh menuconfig         # interactive sdkconfig editor
./idf.sh set-target esp32s3 # switch target chip (requires clean rebuild)
./idf.sh erase-flash        # erase all flash (clears commissioning data)
```

There are no unit tests or linters configured.

## Architecture

This is a Matter device firmware template. The default `app_main.cpp` creates a bare Matter node with:

- Root Node on endpoint 0 (mandatory)
- Event callbacks for commissioning lifecycle
- Attribute update callback (to be filled in by developer)
- Thread support (conditional compilation)

Developers should add their device-specific endpoints (lights, switches, sensors, window coverings, etc.) in the `app_main()` function where the TODO comment is.

### Key files

- `main/app_main.cpp` — Matter node creation, event callbacks, endpoint setup
- `main/app_priv.h` — Shared types, `ABORT_APP_ON_FAILURE` macro, OpenThread config macros

### Dependencies

Declared in `main/idf_component.yml`, resolved automatically by the Component Manager:
- `espressif/esp_matter ^1.4.0` — Matter protocol stack
- `espressif/button ^4` — GPIO button driver

## Conventions

- All source files live in `main/`. This is a single-component ESP-IDF project.
- `sdkconfig.defaults` contains required build settings (HKDF, BLE, partition table, etc). Don't delete entries without understanding Matter requirements.
- The `partitions.csv` uses OTA-capable layout. Changes affect flash addressing.
- The project uses C++17 (`-std=gnu++17` set in project-level CMakeLists.txt).
- Button API uses `iot_button_new_gpio_device()` + `iot_button_register_cb()` (v4 API).
- When using FreeRTOS timer callbacks with `ScheduleLambda`, the timer task stack is set to 4096 bytes.
- After modifying `sdkconfig.defaults`, delete `sdkconfig` and re-run `set-target` to regenerate.
