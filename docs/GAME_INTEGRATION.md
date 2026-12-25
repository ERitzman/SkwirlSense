# Game integration

## Native path (preferred)

A game issues standard controller rumble via its normal supported host interface. SkwirlSense receives and limits it without a resident companion. This is an objective, not a verified promise: games may stop routing vibrations during mouse/keyboard use or select a different controller.

## World of Warcraft Forever first

Target: 1.60.1 / Interface 16001. The public community API reference lists C_GamePad.SetVibration(type, intensity) for this client. Low and High amplitudes are 0..1; duration is game-managed and must be tested. LTrigger/RTrigger are not part of initial mouse support. The API does not take a device ID; do not assume individual routing. Verify API presence, configuration, privileges and actual behavior on the target client before relying on it.

Manual first test: connect a known working controller and confirm gamepad/vibration settings, then try a short low-intensity pulse via supported addon/manual API and explicitly stop both channels. Repeat with an independent receiver logging output, not driving a motor. Do not reuse the earlier per-frame low-health example that creates repeated timers. Use events, state transitions, throttling, cancellation and explicit stop instead. Avoid unbounded effects and overlapping old stop timers.

### Skwirlert (existing related project)

Potential opt-in vibration for buff warning/expiry, Soulstone notices, and other appropriate alerts. Proposed per-alert enable, intensity, pattern, duration and a test button. Preserve existing sound, color and popup settings. The addon should detect API availability, gracefully disable unsupported haptics, and coordinate overlapping alert priorities. No changes to Skwirlert are included here.

### PulseHaptics

Third-party MIT-listed addon with Forever support at [CurseForge](https://www.curseforge.com/wow/addons/pulsehaptics). Investigate its documented test commands, profiles and compatibility before relying on them. Do not bundle, copy, or promise integration until source and license are verified. Test other active rumble addons for conflicts.

| Example cue | Proposed tactile envelope |
|---|---|
| Expiring buff | Two short pulses |
| Expired buff | One strong pulse |
| Low health | Rate-limited heartbeat |
| Soulstone reminder | Three pulses |
| Ability-ready notification | Gentle tap |

These are conceptual patterns, not validated timing/drive settings. Host rumble reports do not necessarily carry cue identities.

## Other games

Native rumble is the broadest potential path. Optional integrations should use documented addon/mod/telemetry APIs where permitted, or an opt-in audio-envelope experiment outside the game process. No memory scanning, input simulation, hooks/injection or bypassing game restrictions. User-visible game and controller support is granted only upon a recorded compatibility test; consult each game's terms and rules before use.

## Desktop mode

Native game rumble remains independent of the optional desktop companion. Non-game cues, accessibility settings and arbitration are described in [Desktop and accessibility](DESKTOP_ACCESSIBILITY.md). Do not allow unsolicited desktop cues to override game output without a user-selected policy.

## Optional sound from the mouse

Native rumble may be mirrored by a generic local hum or tone, synchronized with the vibration. Addons that only call the standard vibration API cannot assign event-specific on-mouse sounds; named sound cues would require a supported explicit integration. No room or system audio analysis is required. Optional on-device sound does not replace in-game sound or graphics. See [audio output](AUDIO_OUTPUT.md).
