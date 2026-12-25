# Architecture (proposed)

## Design boundary

Keep the original mouse MCU, sensor, buttons, connectivity, charging path and proprietary firmware untouched by the receiver's logical interface. A separate BLE MCU receives vibration output only. The first target uses the upstream ESP32-BLE-Gamepad Xbox Series X mode; Generic HID and SInput remain alternative experiments if host routing fails. Do not assume that an advertised Bluetooth gamepad is recognized for native rumble.

The firmware is not a full controller: any mandatory input reports must remain neutral. Do not emit artificial button presses, joystick movements or mouse events, including to force active device routing. A project-branded Bluetooth name may not be retained by the host's controller class driver. Use upstream-approved identifiers only as needed for documented mode compatibility; review licensing and platform terms before distribution.

## Proposed modules

| Component | Responsibility |
|---|---|
| Transport | BLE lifecycle, pairing, reconnect, rumble report parsing |
| Rumble normalization | Convert documented upstream units to normalized low/high intensity; validate report and timestamp |
| Mixer | Translate two channels into one actuator envelope; apply user gain and hardware limits |
| Safety controller | Boot-off, bounded effect duration, monotonic timeout, stop/fault handling, watchdog |
| Actuator driver | Configure DRV2605L for specific LRA, enforce rated/clamp limits, observe diagnostics |
| Diagnostics | Optional bench serial logging without gameplay data or secrets |

A candidate mapping is max(low, high) after normalization, with independent gains as a future calibration option. It is not equivalent to reproducing two physical motors. Avoid interpreting every report as a distinct game event; native rumble usually carries motor levels, not the event identity.

## State machine

```mermaid
stateDiagram-v2
    [*] --> SafeOff
    SafeOff --> Ready: initialized and connected
    Ready --> Active: valid nonzero command
    Active --> Ready: stop or timeout
    Active --> SafeOff: disconnect or fault
    Ready --> SafeOff: disconnect or fault
    SafeOff --> Ready: deliberate successful reinitialization
```

Always clear pending commands on disconnect and reconnect. Unknown, malformed or stale output must never start a motor. Host duration semantics and retransmission cadence are not established; determine a safe bounded timeout from observed reports, hardware ratings and test results. A hardware watchdog / independent shutdown path should be considered. No final timing, limits, or driver register values are approved.

## Expansion

The transport should be replaceable without changing game logic or actuator safety. An optional companion could receive supported game telemetry; it is separate from the baseline, opt-in, and must not read game memory, inject into processes, simulate input or bypass restrictions. No assumption of support for force-feedback steering wheels, adaptive triggers, arbitrary haptic waveform playback or other platforms.

## Non-game event path

A separate optional local desktop companion can normalize explicitly permitted app/system events, apply user-configured cue mappings and rate limits, then route to the selected receiver via a reviewed host rumble API or paired/authenticated control transport. This is distinct from native game output; hardware safety limits, no synthetic inputs, disconnect/timeout and explicit stop still apply. Game/desktop arbitration, privacy, receiver identity and access control require testing. See [desktop and accessibility](DESKTOP_ACCESSIBILITY.md).

## Optional audible output

A separate local tone renderer can consume the same bounded cue envelope as the vibration mixer, with independent gain and mute. Native rumble lacks event identity, so the receiver may mirror intensity/timing with a generic sound, not infer the game event. A supported explicit companion cue can select a distinct local sound, including sound-only mode where chosen. No microphone, audio capture, recognition or streaming is needed or in scope. Audio must share stop, timeout, disconnect, quiet-hours and fault behavior without weakening actuator safety. See [audio output](AUDIO_OUTPUT.md).
