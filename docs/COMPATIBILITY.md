# Compatibility register

All physical-device and game entries begin **NOT TESTED**. Documentation of an upstream API or driver is not proof of working hardware. The preferred host is Windows 10/11; macOS/Linux and console support are exploratory (no console compatibility claim).

| Unit under test | Connection | Scope | Result |
|---|---|---|---|
| Xbox One controller | USB / BLE where applicable | Native low/high rumble | NOT TESTED |
| Xbox Series X/S | USB / BLE | Native low/high rumble | NOT TESTED |
| DualShock 4 | USB / Bluetooth | Native rumble | NOT TESTED |
| DualSense | USB / Bluetooth | Standard rumble only | NOT TESTED |
| ESP32 receiver | BLE Xbox Series X-compatible mode | Pair, output reports, neutral input | NOT TESTED |
| M991 + receiver | Original mouse link + BLE | Simultaneous ordinary pointing and rumble | NOT TESTED |
| Real controller + receiver | Multiple connected devices | Device routing and independence | NOT TESTED |

| Game | Planned validation | Result |
|---|---|---|
| WoW Forever 1.60.1 / Interface 16001 | Native API then addon alerts, keyboard/mouse and controller | NOT TESTED |
| WoW Retail | Same approach, separately verify version | NOT TESTED |
| Diablo IV, Forza, Battlefield, Call of Duty, Cyberpunk 2077 | Native controller rumble while actively using mouse/keyboard, where supported and allowed | NOT TESTED |
| Other PC games | Supported native input/rumble interface; rules permitting | NOT TESTED |

Keep individual game/version records rather than treating the grouped candidates as a single test. Mark a result PASS, PARTIAL, FAIL, BLOCKED or NOT TESTED, with device model, board/firmware version or commit, OS build, transport, game version, test steps and actual observations. Record active controller selection, whether mouse input changes prompts or suppresses rumble, pairing/reconnect, and whether more than one controller is active. Do not simulate activity to evade device selection.

A game that only vibrates while a real controller is active may be unsupported in native mouse usage. Do not suggest anti-cheat bypasses or unsupported hooks. DualSense adaptive triggers, HD rumble and steering force feedback are outside initial scope.

## Desktop and accessibility target register

| Target | Result |
|---|---|
| Windows desktop cue with no game running | NOT TESTED |
| Supported notification, calendar, timer and selected app events | NOT TESTED |
| Keyboard-only and screen-reader companion controls | NOT IMPLEMENTED / NOT TESTED |
| User-defined profiles, quiet hours, mute and game/desktop arbitration | NOT IMPLEMENTED / NOT TESTED |
| Low-vision user evaluation (voluntary) | NOT TESTED |

See [desktop scope](DESKTOP_ACCESSIBILITY.md). Do not treat a supported gamepad as proof of desktop notification or accessibility support.
