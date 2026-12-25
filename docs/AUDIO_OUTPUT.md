# Optional onboard audible feedback (future design)

SkwirlSense could add a small sounder or speaker inside a future mouse variant to produce a quiet hum, short beep or other locally generated alert alongside tactile feedback. This is output only: the device does not listen to external sounds, capture PC audio or use a microphone. It is not an audio-to-haptic converter. Native vibration requires no speaker or companion, and the initial hardware prototype remains vibration-only.

## Output options

| Mode | Mouse behavior |
|---|---|
| Vibration only | Standard LRA output; onboard sound muted |
| Vibration + sound | Quiet optional tone/hum follows cue pulse envelope |
| Sound only | Explicitly selected local audible cue without vibration |
| Silent | Both project outputs muted and pending cues cleared |

Potential example mappings are a quiet matching hum for a sustained vibration, two soft beeps for two vibration pulses, or a short chime for an explicit notification event. These are conceptual effects, not finalized sound assets, timing, volume or hardware. Sound is not required to be audible across a room, and mechanical noise from the actuator itself is not a controlled sound channel.

## How it would work

1. Native rumble arrives as normalized motor levels. The bounded haptic controller maps them to the LRA; the optional tone renderer can follow the same envelope. Rumble alone does not identify whether the game event was a warning, damage or another notification.
2. A supported companion or explicit integration could select a named local cue using a reviewed transport; the mouse can synthesize a short tone locally, without routing general PC sound to the mouse. Native rumble mode must continue to work without a companion.
3. Local device events (e.g., verified low battery or pairing status) could optionally use a separate distinct cue. Do not imply that the receiver already knows the original mouse battery status; measurement/interface required.
4. User chooses vibration intensity, independent sound volume, output profile, preview, mute and quiet hours. Keep default output conservative and sound off unless the user enables it. Global stop, disconnect, timeout, reset and fault must stop both outputs, clear stale work and prevent unwanted replay.
5. Explicit supported cues can distinguish selected alerts; a raw native low/high rumble report must not be represented as a named event.

## Hardware candidates

A tiny sounder/piezo may suffice for simple tones; a miniature speaker with suitable driver could support a softer tonal sound or wider range of effects. No transducer, driver, frequency, acoustic limit, supply connection, enclosure aperture or pinout is specified or approved. Test independent bench hardware before considering combined battery load, shell coupling, acoustic comfort, RF coexistence, optical tracking, fitment and thermal limits. Do not directly attach an unreviewed transducer to GPIO or the battery. See [hardware safety](HARDWARE.md).

## Accessibility and privacy

Local sound is an optional additional sensory channel; it is not a hearing/vision aid certification or a sole alarm channel. Controls should be keyboard and screen-reader accessible, with textual descriptions and a clear mute indicator. Preserve existing host sounds and visual/accessibility alerts by default. No microphone, audio monitoring, screen scraping or general Bluetooth audio streaming. Minimize notification information and avoid broadcasting sensitive message contents through audible speech. Distinctive tones should remain optional and comfortable for the user and people nearby.

## Status

Concept only; no wiring, audio firmware, companion, audio files, validated volume limits or tested device compatibility. Develop as a separate expansion track after the haptic receiver baseline. See [roadmap](../ROADMAP.md), [tests](TESTING.md) and [desktop/accessibility](DESKTOP_ACCESSIBILITY.md).
