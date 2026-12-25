# SkwirlSense

**Game-aware tactile feedback for gaming mice and other PC peripherals.**

SkwirlSense is a source-available research and engineering project to add game-driven vibration to an otherwise conventional gaming mouse, without replacing its original sensor, buttons, wireless system or proprietary firmware.

**Status: design / pre-prototype — December 2026.** No working hardware, firmware release, verified wiring diagram, or game compatibility certification exists yet. Please do not treat this repository as a ready-to-install modification.

## The vision

Imagine feeling a spell warning, low-health heartbeat, collision, weapon recoil or environmental effect through the mouse you already use. Our first target is the Redragon M991-RGB wireless mouse and World of Warcraft Forever 1.60.1, but **neither is a permanent limitation**. The goal is a game-independent, vendor-independent haptic platform.

The intended final installation is internal, wireless, and externally unobtrusive, with no additional dongle on a Bluetooth-capable PC. An isolated bench prototype comes first. Retaining normal mouse operation, safe charging, usable battery life and accurate optical tracking takes precedence over miniaturization.

## How it could work

```mermaid
flowchart TD
    A[Game native rumble] --> D[Host gamepad interface]
    B[Game addon or documented API] --> D
    C[Optional companion integration] --> D
    D --> E[Real Xbox or PlayStation controller]
    D --> F[SkwirlSense BLE receiver]
    F --> G[Normalize and limit rumble commands]
    G --> H[Dedicated haptic driver]
    H --> I[LRA in mouse]
    J[Original mouse sensor and buttons] --> K[Original mouse wireless or USB link]
```

The ESP32-C3 is an independent Bluetooth Low Energy device. The initial receiver candidate is Xbox Series X-compatible BLE, using an upstream gamepad library; the existing mouse link is unchanged. A dedicated DRV2605L haptic driver controls a miniature linear resonant actuator (LRA). All device recognition, power and routing assumptions remain subject to measurement.

Native rumble is the preferred integration: a game sends commands through its usual controller interface, without an always-running project-specific companion. Supported game addons or documented telemetry can provide richer cues. An optional telemetry companion is future research, not a requirement for native operation. SkwirlSense does not need to listen to room or system audio.

![Conceptual diagram: a game or addon sends vibration through the host gamepad interface to PlayStation, Xbox or the SkwirlSense mouse.](docs/images/controller-architecture.svg)

## Controller and game compatibility targets

| Device | Intended support | Status |
|---|---|---|
| Xbox One / Series X/S | Standard low/high rumble | Not tested |
| PlayStation DualShock 4 | Standard rumble on a real controller | Not tested |
| PlayStation DualSense (PS5) | Standard rumble; advanced haptics separate research | Not tested |
| SkwirlSense mouse | Map host low/high rumble to one LRA | Not tested |
| Other compatible gamepads | Where host and game support rumble | Not tested |

The addon layer should use the game's native API, not hard-code a controller brand. The mouse does not need to impersonate both Sony and Xbox devices. Initial Windows BLE/XInput-compatible mode is a candidate, not a guarantee of compatibility. A single fixed-resonance LRA cannot exactly reproduce two independent rumble motors or DualSense adaptive triggers.

![Comparison of two independent controller rumble motors with a single proposed mouse LRA.](docs/images/haptic-comparison.svg)

| Potential application | Examples of cues | Status |
|---|---|---|
| WoW Forever / Retail | Buff warnings, damage, mechanics, heartbeat | First test target; not tested |
| Action RPGs (e.g. Diablo IV) | Combat, impacts, spells | Candidate only |
| Racing games (e.g. Forza) | Road texture, collision, traction | Candidate only |
| Shooters (e.g. Battlefield / Call of Duty) | Recoil, damage, explosions | Candidate only |
| Other games (e.g. Cyberpunk 2077) | Combat, driving, interactions | Candidate only |

A paired controller alone does not prove that a game will send rumble while keyboard/mouse is active. Controller selection, USB versus Bluetooth, physical controllers connected alongside the mouse, platform differences, and game policies must be tested individually. No affiliation with any named vendor or game is implied.

![Proposed use cases for gaming and everyday desktop notifications, including accessibility.](docs/images/use-cases.svg)

## Beyond gaming: desktop notifications and accessibility

SkwirlSense should be useful even when no game is running. An optional, local desktop companion could convert supported application and operating-system events into user-defined tactile cues: incoming messages or calls, calendar reminders, timers, task completion, device connectivity and selected system alerts. Native controller rumble remains independent of this companion. Desktop notifications do not automatically generate controller rumble; the desktop integration must explicitly route supported events to the selected device.

A core accessibility goal is to give people with low vision or moderate visual impairment an additional way to perceive information without needing to look at a screen continuously. Tactile cues may also help users who are deaf or hard of hearing, or anyone who prefers a quieter workspace. Haptics supplement—not replace—screen readers, magnification, audio or visual alerts. This is not an assistive-device certification, medical claim, or sole channel for safety-critical information.

Proposed controls include per-event enable/disable, distinct learnable patterns, adjustable intensity and duration, test/preview, quiet hours, a global stop/mute, and separate Gaming, Desktop, Accessibility and Silent profiles. The companion interface should be keyboard operable, screen-reader friendly, high contrast, scalable and not rely on color or vibration alone. Participation by people with lived experience is welcome; effectiveness and comfort must be tested voluntarily.

See [Desktop and accessibility design](docs/DESKTOP_ACCESSIBILITY.md) for scope, examples, privacy and design requirements.

## Optional onboard audible feedback

A future mouse hardware variant could pair each tactile pulse with a quiet, locally generated hum, beep or chime using a small speaker or suitable sounder. The sound could come only from the mouse, accompany existing game/system alerts, or be disabled. Independent volume, tone, mute and test controls are proposed; native rumble can drive a generic synchronized sound envelope without interpreting the event. Event-specific sounds require an explicit supported cue source. No microphone, room-audio listening, audio capture or host audio streaming is needed for this feature.

The first prototype remains vibration-only. An optional audio module must pass separate power, fitment, noise and safe-output reviews; it is not required for haptics or accessibility. See [onboard audible feedback](docs/AUDIO_OUTPUT.md).

## First prototype

| Component | Candidate |
|---|---|
| Host | Windows 10/11 with Bluetooth LE |
| Mouse | Redragon M991-RGB (exact internal revision TBD) |
| MCU | ESP32-C3 SuperMini |
| Driver | DRV2605L assembled breakout |
| Actuator | NFP-ELV080935 (8 × 9 × 3.5 mm, 170 ± 10 Hz, 0.9 Vrms AC nominal) |
| Bench power | Independent regulated, current-limited supply |
| Final power | Unresolved; no battery tap or wiring approved |

See [hardware plan and safety](docs/HARDWARE.md) and [candidate BOM](hardware/BOM.md). The earlier single-transistor 170 Hz PWM proposal is superseded: a unipolar switch is not a suitable controlled AC drive for this LRA. Do not use it as a construction guide.

## Getting involved

There is not yet a binary to install, but there is plenty to contribute:
- Review BLE rumble routing and exact upstream interfaces.
- Test a real Xbox or PlayStation controller with native game vibration.
- Develop a passive receiver that logs output reports without generating game inputs.
- Review LRA driving, power budget, mechanical coupling and antenna placement.
- Document device/game compatibility with reproducible evidence.
- Design safe, optional cue and intensity controls for game and desktop integrations.
- Contribute accessibility feedback, keyboard/screen-reader testing and tactile cue design, including negative results.

[Open an issue](https://github.com/ERitzman/SkwirlSense/issues/new/choose) to propose work or report results; [fork the repository](https://github.com/ERitzman/SkwirlSense/fork) to contribute changes. Small, independently reviewable pull requests are welcome. Documentation, hardware review and test evidence are as valuable as code.

```sh
git clone https://github.com/ERitzman/SkwirlSense.git
cd SkwirlSense
```

For a pull request, clone your own fork, branch from main, and follow [CONTRIBUTING.md](CONTRIBUTING.md). No toolchain installation is needed to review the current documentation.

## Documentation / repository map

| File or directory | Purpose |
|---|---|
| [Roadmap](ROADMAP.md) | Phases, acceptance gates and contributor work |
| [Architecture](docs/ARCHITECTURE.md) | Protocol and firmware boundaries |
| [Hardware](docs/HARDWARE.md) | Electrical and mechanical safety gates |
| [Compatibility](docs/COMPATIBILITY.md) | Controller, OS and game coverage matrix |
| [Testing](docs/TESTING.md) | Bench and in-game test plans |
| [Game integration](docs/GAME_INTEGRATION.md) | WoW, Skwirlert, PulseHaptics and other games |
| [Desktop and accessibility](docs/DESKTOP_ACCESSIBILITY.md) | Non-game notifications, accessible control and privacy |
| [Onboard audible feedback](docs/AUDIO_OUTPUT.md) | Optional synchronized hum or tone; audio output only |
| [References](docs/REFERENCES.md) | Upstream documentation and licenses |
| [hardware/](hardware/BOM.md) | Candidate bill of materials |
| [firmware/](firmware/README.md) | Future receiver and motor-controller code |
| [tools/](tools/README.md) | Future host-side diagnostics |
| [integrations/](integrations/README.md) | Future optional game integrations |
| [Contributing](CONTRIBUTING.md) | Fork, branch, issue and PR process |
| [Licensing guide](LICENSING.md) | Community use, commercial licensing and previous versions |
| [Security](SECURITY.md) | Safety and security reporting |
| [Changelog](CHANGELOG.md) | Project history |

## Principles

Read-only event observation via supported interfaces; no input automation, simulated game actions, memory reading, DLL injection, proprietary mouse firmware modification, anti-cheat evasion, or unsupported integrations. No host utility, external dependency, or new hardware purchase is assumed approved. Respect game rules, upstream licenses and privacy. Stop vibration on disconnect, timeout, fault, reboot or explicit stop.

Future research may cover additional mice, wired peripherals, palm rests, mouse pads and desktop/accessibility integrations. These are ideas, not committed features.

## License

[SkwirlSense Community and Commercial License v1.0](LICENSE.md) applies to covered project-owned materials offered under these terms. Permitted personal, accessibility and noncommercial community use is free with the required attribution; commercial use of covered materials requires separate written licensing. See the [licensing guide](LICENSING.md). Prior MIT-licensed material retains its existing permissions. Third-party dependencies and trademarks retain their own terms. Hardware experiments are at your own risk; this repository is not a certified electrical design or safety approval.
