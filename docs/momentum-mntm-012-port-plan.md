# Momentum mntm-012 -> T-Embed CC1101 port

Upstream: https://github.com/Next-Flip/Momentum-Firmware/releases/tag/mntm-012
Upstream release date: 2025-12-31 (latest GitHub release checked 2027-01-01).
Base: T-Embed port main + `fix/dualboot-online-wifi-reconnect`.

## Non-negotiable compatibility requirements

- Keep T-Embed CC1101 ESP32-S3 board initialization, pin assignments, ST7789 display, rotary encoder, SD card and power management.
- Preserve the existing DualBoot partition/recovery mechanism, online catalogue, SD installs, OTA and web flasher compatibility.
- Preserve Wi-Fi stack, saved-network reconnect, BLE/NimBLE and their shared memory/radio lifecycle; do not overwrite with Flipper-specific drivers.
- Keep existing ESP32-specific applications: Wi-Fi tools, wardriving, ESP-NOW/Buddy, NRF24, streaming, macros, power profiler, media and custom apps.
- Preserve CC1101 SubGHz, PN532 NFC, infrared, USB HID, FIDO2, storage layouts and user settings.
- Do not silently enable Flipper-only hardware apps (iButton, 1-Wire, expansion GPIO) without corresponding hardware support.

## Upstream mntm-012 changes to port selectively

- Momentum Settings: main menu directories and generic files; skip lockscreen sliding animations.
- Desktop: directory keybinds; GUI/control centre improvements.
- JavaScript SDK 1.0: submenu children API, widget button event object; new GUI views (button_menu, button_panel, menu, number_input, popup, vi_list).
- NFC and SubGHz protocol improvements, subject to existing ESP32 HAL and available hardware.
- Archive, BadUSB and app updates where compatible with T-Embed's controls and resources.

## Work stages (not yet implemented)

1. Record upstream source SHA and inventory differences against this fork, including all port-specific files.
2. Port core interfaces and settings with backward-compatible storage migration.
3. Adapt GUI and JS APIs to 320x170 screen and rotary input.
4. Port compatible protocol/app updates without replacing ESP32-specific HAL.
5. Compile with ESP-IDF v5.4.1 and run existing host tests and firmware CI.
6. Hardware-test cold boot, BLE, Wi-Fi online search, DualBoot switching and recovery, SD/OTA update, CC1101, NFC and USB.
7. Only then mark release compatible and merge.

**Status:** Planning and baseline branch only. No upstream firmware source has been merged yet. Do not flash an upstream Flipper Zero binary to T-Embed.
