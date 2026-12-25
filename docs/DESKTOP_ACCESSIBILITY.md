# Desktop use and accessibility (proposed)

SkwirlSense is intended for any suitable PC peripheral, not only a game. Low-vision and moderately visually impaired users are an important audience; accessibility must influence the design from the beginning, not be added after release. No desktop companion or accessibility evaluation exists yet.

## Candidate non-game events

| Event | Illustrative cue | Control |
|---|---|---|
| Incoming selected chat message or email | Single short tap | App/channel allowlist, no content needed |
| Incoming call or meeting | Two pulses | User-selected source |
| Calendar reminder | Three gentle taps | Lead time and quiet hours |
| Timer, task or download completion | One longer pulse | Explicit supported integration |
| Device connection / low battery | Distinct short pattern | Optional; preserve OS indication |
| Focus timer or break reminder | Gentle periodic cue | User-set interval |
| Accessibility event from supported app | User-assigned pattern | Explicit opt-in; no general screen scraping |

Patterns are examples only, no validated durations or intensities. Unlimited notifications or physical vibration may distract, fatigue or be uncomfortable. Start conservatively and allow immediate stop, mute, per-event enable and safe bounded intensity. Do not use vibration as the sole channel for critical alerts (fire, emergency, medical or security alerts).

## Profiles and controls

- Gaming: native rumble, with desktop cues disabled unless selected.
- Desktop: selected app/system notifications, optional calendar and productivity cues.
- Accessibility: distinguishable, configurable cues, optionally alongside visual/audio/screen-reader output.
- Silent: stop/mute all project-generated effects; no surprise replay after unmute.
- Independent app/rule controls, intensity and pattern preview, quiet hours, priority, cooldown/rate limiting, maximum effect length and no stale queue after reconnect.
- Keyboard-only setup, logical focus order, screen-reader labels, scalable text, high contrast, no color-only information, clear connection and muted status, accessible test and emergency stop. Preserve standard OS notifications and assistive tools.
- Do not claim every user will perceive or interpret a cue. Recruit participants voluntarily, including low-vision users, and document comfort, distinguishability, false/missed cues and preferences. No disclosure of medical information needed.

## Candidate host architecture

An optional local companion listens only to explicitly supported, consented OS/application interfaces; normal desktop notifications do not natively become gamepad rumble. The companion may use a reviewed host rumble API or a separate paired/authenticated local control channel if the initial receiver can reliably support it. This remains an engineering decision, not implemented functionality. Native game mode should never require the desktop process.

Event normalization maps a source and user-configured event category to a cue, arbitration suppresses repeats and overlapping alerts, then the transport addresses the intended receiver. Do not assume controller enumeration uniquely distinguishes a real controller from our emulated device; require explicit selection and robust identity/reconnect testing. Stop on disconnect, app exit, mute or safety timeout; the hardware's own safety layer remains authoritative. Desktop/game concurrency must have a clear mode and priority policy—avoid both processes fighting over the same motors. No synthetic game input, process injection or attempts to bypass game restrictions.

## Privacy and limitations

Prefer local operation, least privilege, explicit per-app opt-in, no cloud requirement, no notification text/body storage, no account credential collection, no continuous screen or clipboard capture, and no keylogging. Avoid blanket notification access; where supported APIs require broader permission, explain it and provide opt-out. Do not claim every OS or app exposes usable notification events. If an integration is not possible through supported APIs, report it as unsupported rather than bypass access controls. The initial platform is Windows 10/11; macOS/Linux are exploratory.

## Acceptance requirements

1. Select and address the correct device without any game running; stop works while disconnected, on re-pairing and on companion exit.
2. Exercise permitted synthetic test events before connecting real user applications; validate profiles, opt-out, previews, repeated events, quiet hours and game/desktop conflicts.
3. Demonstrate keyboard and screen-reader setup without relying on a visual-only or tactile-only indicator.
4. Verify no sensitive message contents in transport or logs, no external network required for local cues, and no unauthorized monitoring.
5. Test with voluntary users, include people with low vision where possible, document both positive and negative usability evidence. No claims of assistive-device certification or clinical benefit.

See [architecture](ARCHITECTURE.md), [testing](TESTING.md) and [roadmap](../ROADMAP.md).

## Optional onboard audible cues

Where a future hardware variant includes a sounder, offer vibration-only, quiet synchronized hum/tone, sound-only where explicitly selected, and silent modes; user-controlled volume is separate from vibration intensity. This may provide an additional local cue for users who prefer audible feedback or have difficulty perceiving tactile alerts, without relying on a connected headset or speakers. Preserve screen-reader, visual and operating-system feedback unless the user independently chooses otherwise. No microphone or audio monitoring. Quiet hours, global mute, stop and sensory comfort are required. See [audio output](AUDIO_OUTPUT.md).
