# Development roadmap

Status as of 2026-12-25: all phases are planned; no physical validation has taken place. Do not interpret a successful compile or pair as an end-to-end pass.

| Phase | Work | Exit evidence |
|---|---|---|
| P001 | Native gamepad baseline | Actual Xbox and DualShock/DualSense rumble, game/build/OS/transport recorded |
| P002 | ESP32 BLE receiver, actuator disconnected | Enumerates, pairs, reconnects; neutral input; no synthesized game actions |
| P003 | Host-to-receiver routing | Capture low/high/stop reports; verify mouse/keyboard active, controller selection, reconnect and multiple controllers |
| P004 | Isolated haptic bench | Reviewed driver design, actuator limits, measured current/temperature and stop-on-fault |
| P005 | WoW end-to-end | Confirm Skwirlert or PulseHaptics cue reception, stop, overlapping alerts, ordinary gameplay unaffected |
| P006 | Mechanical survey | Actual mouse revision, cavity dimensions, sensor/antenna/battery locations; reversible mounting evaluation |
| P007 | Power design review | Measured load, approved supply design, charging/sleep behavior, protection and thermal margin |
| P008 | Internal prototype | Mechanical/electrical review passed; safe reversible install with no external cable |
| P009 | Regression/compatibility | Battery, RF, tracking, button operation, charging, games and long-session behavior |
| P010 | First community release | Reviewed build instructions, pinned versions, reproducible tests, limitations and license audit |

P006–P008 must not authorize opening or modifying a live battery-powered device. Any internal integration requires separate review by someone qualified to assess Li-ion power and mechanical risk.

## Work packages for contributors

- **WP-01**: Document real controller baselines (no custom hardware required).
- **WP-02**: Inspect upstream BLE stack, exact rumble getters/units/stop semantics, supported board versions and licenses.
- **WP-03**: Propose a receive-only firmware module and test report parser.
- **WP-04**: Review dedicated haptic driver settings and actuator data.
- **WP-05**: Prepare measurement checklist and repeatable test protocol.
- **WP-06**: Submit mouse-revision photos/measurements with private identifiers removed and appropriate permission.
- **WP-07**: Add game compatibility reports, including negative results.
- **WP-08**: Design optional integration interface and alert collision handling.

Claim work by opening or commenting on an issue to reduce duplicate efforts. No deadlines or release dates are promised. Prioritize P001–P003 before committing to an internal build.

## Parallel research track: desktop and accessibility

| Work | Evidence |
|---|---|
| D001: Local desktop test event | Device selected, cue emitted with no game running, stop tested |
| D002: Companion interface and rules | Explicit opt-in, no content storage, profiles, priority, mute and quiet hours |
| D003: Accessible interaction | Keyboard-only, screen-reader and scalable/high-contrast interface checks |
| D004: Voluntary user evaluation | Low-vision and other users; comfort, distinguishability, qualitative feedback and limits |
| D005: Desktop/game coexistence | No conflicting output, accidental device selection or gameplay interference |

This track does not delay or override P001–P005 hardware safety gates. D001 may use a real controller for early host-side work. See [desktop design](docs/DESKTOP_ACCESSIBILITY.md).

- **WP-09**: Propose a local-only desktop event adapter with explicit source permission and device selection.
- **WP-10**: Review accessible controls and tactile vocabulary; recruit voluntary testers without collecting unnecessary personal information.

## Optional expansion track: onboard audio output

- A001: Define generic synchronized hum/tone, volume/mute and shared stop behavior; no audio capture.
- A002: Evaluate miniature sounder vs speaker/driver on isolated bench, after haptic baseline; measure combined load and acoustics.
- A003: Optional explicit event-specific cue selection and user profiles, including sound-only when chosen.
- A004: Validate comfort, timing, accessibility usability, safe shutdown, fit, battery and tracking/RF coexistence before any internal variant.

This is a separate future feature, not a blocker or dependency for the vibration-only first prototype. See [audio design](docs/AUDIO_OUTPUT.md).
