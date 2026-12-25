# References and dependency review

These are research sources, not bundled third-party materials. Pin reviewed releases/commit hashes and record actual license terms before implementation or redistribution.

## Wireless, host, tooling

- [ESP32-BLE-Gamepad](https://github.com/lemmingDev/ESP32-BLE-Gamepad) — upstream README describes Generic, SInput and Xbox-compatible modes and ESP32-C3 support.
- [Upstream Series X example](https://github.com/lemmingDev/ESP32-BLE-Gamepad/blob/master/examples/XInput/XInputSeriesX/XInputSeriesX.ino) — illustrates output report getters; deliberately generates controller test inputs, which must NOT be copied into a receive-only device.
- [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) — candidate BLE stack.
- [Arduino ESP32 core](https://github.com/espressif/arduino-esp32); [2.x to 3.x migration](https://docs.espressif.com/projects/arduino-esp32/en/latest/migration_guides/2.x_to_3.0.html) — older ledcSetup/ledcAttachPin functions were removed.
- [Microsoft XINPUT_VIBRATION](https://learn.microsoft.com/en-us/windows/win32/api/xinput/ns-xinput-xinput_vibration) — two rumble motor levels.
- [Pygame joystick](https://www.pygame.org/docs/ref/joystick.html) — optional diagnostic interface.

## Hardware

- [Espressif ESP32-C3 schematic guidelines](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/schematic-checklist.html)
- [TI DRV2605L](https://www.ti.com/product/DRV2605L), [datasheet](https://www.ti.com/lit/ds/symlink/drv2605l.pdf)
- [NFP-ELV080935 actuator specifications](https://nfpmotor.com/8mm-x-9mm-rectangular-linear-resonant-actuator-model-nfp-elv080935-using-for-wearable-device-haptic-feedback)
- [Adafruit DRV2605L breakout guide](https://learn.adafruit.com/adafruit-drv2605-haptic-controller-breakout)

## World of Warcraft

- [Community API reference: C_GamePad.SetVibration](https://warcraft.wiki.gg/wiki/API_C_GamePad.SetVibration)
- [PulseHaptics](https://www.curseforge.com/wow/addons/pulsehaptics) — Forever/Retail listed. Source link and exact commands still need verification.
- [WoW addon reference collection](https://github.com/Atraeau/WoW-Addons) — research lead, verify applicability/license to Forever before reuse.

Dependency versions remain unpinned because no implementation exists. Document source, version, license, attribution, security considerations, compatibility and reproducible build evidence before adoption. Do not redistribute vendor firmware, copyrighted assets, copyrighted music or proprietary game files.
