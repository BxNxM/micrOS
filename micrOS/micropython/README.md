
# Micropython images - source

## Custom micrOS builds

Custom micrOS firmware images are built by:

```bash
python3 toolkit/micrOSImageBuilder.py
```

The builder creates stable MicroPython ESP32 images with the direct
`micrOS/source/*.py` runtime core frozen into firmware. This includes
`main.py`, so a board flashed with a `micrOS-*` image boots micrOS directly
from the firmware image. Runtime web assets and the minimum LM/IO modules are
still copied after flashing by the DevToolKit resource copier.

Current custom image targets:

- `micrOS-esp32-1.28.0-3.6.0-0.bin`
- `micrOS-esp32c3-1.28.0-3.6.0-0.bin`
- `micrOS-esp32c6-1.28.0-3.6.0-0.bin`
- `micrOS-esp32s3-1.28.0-3.6.0-0.bin`

Supported builder device IDs:

```bash
python3 toolkit/micrOSImageBuilder.py --list-devices
```

- `esp32` -> `ESP32_GENERIC`
- `esp32c3` -> `ESP32_GENERIC_C3`
- `esp32c6` -> `ESP32_GENERIC_C6`
- `esp32s3` -> `ESP32_GENERIC_S3`

Build only one image with:

```bash
python3 toolkit/micrOSImageBuilder.py --device esp32s3
```

Build settings, pinned MicroPython/ESP-IDF versions, output filename format,
supported devices, and the post-flash release resource profile are defined in:

```text
toolkit/micrOSImageConfig.json
```

Default builder paths:

- MicroPython checkout: `toolkit/workspace/build/micropython-<release-tag>`.
  Changing the pin selects a separate checkout on the next build.
- ESP-IDF checkout: `toolkit/workspace/build/esp-idf`
- ESP-IDF tools: `toolkit/workspace/build/esp-idf-tools`
- temporary manifests and generated board overlays:
  `toolkit/workspace/build/micrOSImageBuilder`
- firmware output: `micrOS/micropython`

The generated custom board overlay appends `[micrOS]` to the MicroPython
machine description. micrOS exposes that marker through `system info` and uses
it for release-mode detection (`hello:...:rel`).

### Deployment behavior

The DevToolKit USB deployment path selects its mode from the firmware basename:

- `micrOS-*` images are treated as release/prebuilt micrOS firmware. The core is
  already frozen, so deployment copies only the configured web assets and
  minimum LM/IO modules from the precompiled workspace.
- stock MicroPython images keep the legacy development behavior and receive the
  full precompiled micrOS file set after flashing.

USB updates preserve the connected node configuration separately, then restore
`node_config.json` after the resource copy. Full OTA also detects release-mode
devices and skips root-level frozen core uploads while still updating modules,
IO maps, web assets, and config.

## Basic models

- **2/5**⭐️ esp32 [ESP32\_GENERIC](https://micropython.org/download/ESP32_GENERIC/)

- **1/5**⭐️ esp32c3 [ESP32\_GENERIC\_C3](https://micropython.org/download/ESP32_GENERIC_C3/)

- **2/5**⭐️ esp32s2 [ESP32\_GENERIC\_S2](https://micropython.org/download/ESP32_GENERIC_S2/)

- **2/5**⭐️ esp32s2-LOLIN_MINI [LOLIN\_S2\_MINI](https://micropython.org/download/LOLIN_S2_MINI/)

## Pro models

- **5/5**⭐️ esp32s3 [ESP32\_GENERIC\_S3](https://micropython.org/download/ESP32_GENERIC_S3/)

> Micropython **esp32s3 default flash size: 8Mb**

> Additional esp32s3 4MB flash support

- **5/5**⭐️ esp32s3\_spiram\_oct [ESP32\_GENERIC\_S3 - Octal-SPIRAM](https://micropython.org/download/ESP32_GENERIC_S3/) 

- **4/5**⭐️ esp32\_spiram [ESP32\_GENERIC - SPIRAM](https://micropython.org/download/ESP32_GENERIC/) - classic ESP32 with PSRAM (WROVER modules, M5Stack M5Paper)

> Image: `esp32_spiram-20260824-v1.29.0.bin` = official `ESP32_GENERIC-SPIRAM-20260824-v1.29.0.bin` (stock MicroPython, development deployment mode)

> SPIRAM is optional at runtime (`CONFIG_SPIRAM_IGNORE_NOTFOUND`), the classic ESP32 maps max. 4 MB of PSRAM to the heap

> Deploy uses `--flash_size detect`: the filesystem (`vfs`) grows to the end of the real flash (e.g. 16 MB on M5Paper)

- tinypico [UM\_TINYPICO](https://micropython.org/download/UM_TINYPICO/)

- **4/5**⭐️ esp32cam [micropython-camera-driver
](https://github.com/lemariva/micropython-camera-driver/tree/master/firmware)

- **4/5**⭐️ esp32c6 [ESP32C6](https://micropython.org/download/ESP32_GENERIC_C6/)

## Experimental models

- rpi-pico-w [RPI\_PICO\_W](https://micropython.org/download/RPI_PICO_W/)

--------------------------------------------------------------------
--------------------------------------------------------------------

# Image manipulation - 4MB flash

> Support esp32s3 4Mb flash

> Default esp32s3 image flash memory (disk) requirement: 8Mb

## Issue: `ESP_ERR_FLASH_NOT_INITIALISED`

```bash
  File "inisetup.py", line 38, in setup
  File "inisetup.py", line 7, in check_bootsec
OSError: (-24579, 'ESP_ERR_FLASH_NOT_INITIALISED')
MicroPython v1.24.1 on 2024-11-29; Generic ESP32S3 module with ESP32S3
Type "help()" for more information.
```

### Fix:

```bash
pip install mp-image-tool-esp32

mp-image-tool-esp32 -f 4M --resize vfs=2M ESP32_GENERIC_S3.bin
```

| Parameter                 | Meaning                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------- |
| `-f 4M`                   | Set the **total flash size** to **4 megabytes**.                                   |
| `--resize vfs=2M`         | Resize the **VFS (file system)** partition to **2 MB**.                            |
| `ESP32_GENERIC_S3-...bin` | Input file: a MicroPython binary image targeting ESP32-S3 (default for 8MB flash). |
