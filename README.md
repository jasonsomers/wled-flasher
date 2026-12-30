# RGB2Go WLED Flasher

Browser-based WLED firmware installer for RGB2Go controllers.

**Live site:** https://jasonsomers.github.io/wled-flasher/

New firmware versions are added alongside older releases; previous versions remain selectable.

[16.1.0 release and matching source](https://github.com/jasonsomers/RGB2Go-WLED/releases/tag/v16.1.0-rgb2go)

## Requirements
- Chrome or Edge (WebSerial API required — Firefox and Safari not supported)
- CP210x or CH340 USB serial driver installed
- Data-capable USB cable (not a charge-only cable)

## Flashing speed compatibility

This site uses the direct `esptool-js` bundle in `vendor/rgb2go-direct-flasher/`, rather than the ESP Web Tools install-dialog wrapper. Both the ESP ROM connection and post-stub flashing use **115200 baud**. After flashing, the bundled Improv Wi-Fi wizard reopens the port at 115200 for network scan/manual SSID provisioning, then displays the URL reported by the controller and an **Open WLED in browser** link. This deliberate compatibility default avoids high-baud USB-UART failures observed on some CP210x controller batches. Keep every `.mjs` asset in that directory together when deploying.


## Supported Controllers

### Solo2Go (ESP32)
| Version | Base | Ethernet | Differential | DMX | Ethernet+DMX | OLED | IR Remote |
|---|---|---|---|---|---|---|---|
| 0.15.0 | ✓ | ✓ | | ✓ | ✓ | | |
| 0.15.1 | ✓ | ✓ | | ✓ | ✓ | | |
| 0.15.3 | ✓ | ✓ | | ✓ | ✓ | ✓ | |
| 0.15.4 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | |
| 16.0.0 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | |
| 16.0.1 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| 16.1.0 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### Duo2Go - Rev 1 (ESP8266)
| Version | Base | 160 MHz |
|---|---|---|
| 0.13 | ✓ | |
| 0.14.4 | ✓ | ✓ |
| 0.15.0 | | ✓ |
| 0.15.1 | | ✓ |
| 16.1.0 | | ✓ |

Back up settings and presets before installing 16.1.0 on Rev 1. A clean install was tested on hardware; preserving settings during an upgrade has not been tested. Use this build only on the original ESP8266, not an ESP32-converted Rev 1.

### Duo2Go - Rev 2 (ESP32)
| Version | Base | DMX |
|---|---|---|
| 0.14.4 | ✓ | |
| 0.15.0 | ✓ | |
| 0.15.1 | ✓ | |
| 0.15.3 | ✓ | ✓ |
| 0.15.4 | ✓ | ✓ |
| 16.0.0 | ✓ | ✓ |
| 16.0.1 | ✓ | ✓ |
| 16.1.0 | ✓ | ✓ |

### Tetra2Go (ESP32)
| Version | Base | Ethernet | Differential | OLED | IR Remote |
|---|---|---|---|---|---|
| 0.15.0 | ✓ | ✓ | ✓ | ✓ | |
| 0.15.1 | ✓ | ✓ | ✓ | ✓ | |
| 0.15.3 | ✓ | ✓ | ✓ | ✓ | |
| 0.15.4 | ✓ | ✓ | ✓ | ✓ | |
| 16.0.0 | ✓ | ✓ | ✓ | ✓ | |
| 16.0.1 | ✓ | ✓ | ✓ | ✓ | ✓ |
| 16.1.0 | ✓ | ✓ | ✓ | ✓ | ✓ |

### Octa2Go (ESP32)
| Version | Base | Ethernet | OLED | IR Remote |
|---|---|---|---|---|
| 0.15.0 | ✓ | ✓ | ✓ | |
| 0.15.1 | ✓ | ✓ | ✓ | |
| 0.15.3 | ✓ | ✓ | ✓ | |
| 0.15.4 | ✓ | ✓ | ✓ | |
| 16.0.0 | ✓ | ✓ | ✓ | |
| 16.0.1 | ✓ | ✓ | ✓ | ✓ |
| 16.1.0 | ✓ | ✓ | ✓ | ✓ |

### Matrix2Go (ESP32)
| Version | Base |
|---|---|
| 16.0.0 | ✓ |
| 16.0.1 | ✓ |
| 16.1.0 | ✓ |

## Add-on Modules

| Module | Description | Available On |
|---|---|---|
| OLED | Status display module | Solo2Go, Tetra2Go, Octa2Go |
| Ethernet | Wired LAN8720 network module | Solo2Go, Tetra2Go, Octa2Go |
| Differential | 4 extra outputs via differential receiver | Solo2Go, Tetra2Go |
| DMX | Pixel-to-DMX adapter | Solo2Go, Duo2Go Rev 2 |
| IR Remote | Infrared remote receiver | Solo2Go, Tetra2Go, Octa2Go (16.0.1 and later) |

**Selection rules:**
- OLED, Differential, and IR Remote builds are fully exclusive — cannot be combined with anything else
- Ethernet and DMX can be selected together on Solo2Go only (produces Eth+DMX firmware)
- On controllers without DMX, Ethernet is also exclusive

## Known Issues

**Ethernet cold-boot (16.0.x):** On some controllers, powering on with an Ethernet cable connected may prevent a successful boot. This appears to be a regression introduced in WLED 0.16.0. A workaround delay has been added to the RGB2Go firmware builds. If you experience this issue, power on without the cable, wait 10 seconds, then connect the cable.

## Repo Structure

```
index.html                          # Main flasher page
.nojekyll                           # Disables Jekyll so GitHub Pages serves index.html
bins/
  esp32-common/
    bootloader.bin                  # Shared ESP32 bootloader (all ESP32 controllers)
    partitions.bin                  # Shared partition table
    boot_app0.bin                   # Shared OTA selector
  solo2go/
    manifest_<ver>_<addon>.json
    WLED_<ver>_Solo2Go.bin
    WLED_<ver>_Solo2Go-Eth.bin
    WLED_<ver>_Solo2Go-Diff.bin
    WLED_<ver>_Solo2Go-DMX.bin
    WLED_<ver>_Solo2Go-Eth-DMX.bin
    WLED_<ver>_Solo2Go-OLED.bin
    WLED_<ver>_Solo2Go-IR.bin
  duo2go_v1/
    manifest_<ver>_<label>.json
    WLED_<ver>_Duo2Go.bin
    WLED_<ver>_Duo2Go_160.bin
  duo2go_v2/
    manifest_<ver>_<addon>.json
    WLED_<ver>_Duo2Go_v2.bin        # Note: underscore before v2 on newer builds
    WLED_<ver>_Duo2Go-DMX.bin       # Note: hyphen for DMX variant
  tetra2go/
    manifest_<ver>_<addon>.json
    WLED_<ver>_Tetra2Go.bin
    WLED_<ver>_Tetra2Go-Eth.bin
    WLED_<ver>_Tetra2Go-Diff.bin
    WLED_<ver>_Tetra2Go-OLED.bin
    WLED_<ver>_Tetra2Go-IR.bin
  octa2go/
    manifest_<ver>_<addon>.json
    WLED_<ver>_Octa2Go.bin
    WLED_<ver>_Octa2Go-Eth.bin
    WLED_<ver>_Octa2Go-OLED.bin
    WLED_<ver>_Octa2Go-IR.bin
  matrix2go/
    manifest_<ver>_base.json
    WLED_<ver>_Matrix2Go.bin
```

## ESP32 vs ESP8266 Flashing

**ESP32 controllers** (Solo2Go, Duo2Go Rev 2, Tetra2Go, Octa2Go, Matrix2Go) require four files flashed at specific offsets. The manifests handle this automatically using the shared files in `bins/esp32-common/`.

**ESP8266 controllers** (Duo2Go Rev 1) use a single binary flashed at offset 0.

## Adding New Firmware

1. Upload the `.bin` file to the appropriate `bins/<controller>/` folder
2. Copy an existing manifest JSON, update the `name`, `version`, and firmware `path`
3. Add the version option to the controller's entry in `index.html`
4. Update the revision date in the footer of `index.html`

## Driver Downloads

- **CP210x (Silicon Labs):** https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers
- **CH340/CH341 (WCH):** https://www.wemos.cc/en/latest/ch340_driver.html

Both drivers can be installed simultaneously — Windows will auto-select the correct one.

## Support

support@rgb2go.com | https://rgb2go.com
