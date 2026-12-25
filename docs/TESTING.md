# Test strategy and evidence

Perform tests in phase order per [roadmap](../ROADMAP.md). No live battery work or internal mouse wiring until hardware review gates pass.

| ID | Test | Expected evidence |
|---|---|---|
| T001 | Real controller on host and game | Low/high/stop functionality and model/transport recorded |
| T002 | BLE receiver without actuator | Enumerates, pairs and reconnects with only neutral controls |
| T003 | Host sends low/high/zero | Raw report and interpreted normalized values match documented protocol |
| T004 | Idle, disconnect, timeout, malformed reports | Motor request stays/returns zero; no stale restart |
| T005 | Reconnect, reboot, reset | Starts idle, requires fresh valid command |
| T006 | Multiple gamepads + ordinary mouse/keyboard usage | Report routing explicitly recorded; no synthetic input |
| T007 | Isolated driver bench | Rated/clamp voltage reviewed, output/current/temperature measured; fail-off verified |
| T008 | Short/long and overlapping alert effects | Bounded intensity/duration, stop takes precedence |
| T009 | WoW manual native pulse | Receive/stop records on specific game build |
| T010 | Skwirlert/PulseHaptics trial | User-selected cue, successful stop, no conflicting timers or repeated uncontrolled output |
| T011 | Post-review mechanical test | No sensor drift, missed clicks, wheel obstruction, rattling or RF dropouts |
| T012 | Post-review integrated power | Charging, idle draw, runtime, shutdown, protection and thermal behavior |
| T013 | Other game / controller test | Result recorded in compatibility register with exact configuration |

For host tests, start with the actuator disconnected and log commands. A future pygame test utility must enumerate/select the intended device, use Joystick.rumble(low, high, duration_ms) with amplitudes 0..1, check the boolean result and call stop_rumble() in cleanup. Not every SDL device exposes rumble. Do not default to the first connected controller or leave an indefinite effect active. No Python package is required just to contribute documentation.

## Record template

```text
Test ID:
Date / timezone:
Tester (optional pseudonym):
Game / exact build:
OS build:
Controller, board revision, mouse revision:
Transport and active devices:
Firmware commit + exact dependency versions:
Preconditions:
Steps / expected:
Actual:
Result: PASS / PARTIAL / FAIL / BLOCKED / NOT TESTED
Evidence (redacted logs or measurements):
Known limits / follow-up:
```

For hardware tests also record instrument setup, rated limits, peak/idle current, temperature and stop behavior. Do not post device serial numbers, Bluetooth addresses, account identifiers, real names of other players or unredacted logs. Report failures even if they are intermittent.

## Desktop/accessibility verification (planned)

| ID | Test | Expected evidence |
|---|---|---|
| T014 | Selected local test event, no game running | Correct receiver and bounded cue, clean stop |
| T015 | Disabled source, quiet hours, mute, duplicate events | No unwanted cue; no stale replay |
| T016 | Game/desktop simultaneous requests | Defined arbitration; native game operation unaffected |
| T017 | Keyboard and screen reader navigation | All controls usable, labels and status intelligible |
| T018 | Voluntary accessibility usability session | Distinguishability, comfort, preferences, missed/false cues; no clinical claims |
| T019 | Privacy and permissions | Opt-in source, minimal event metadata, local-only output, no secrets/content logs |

See [desktop acceptance requirements](DESKTOP_ACCESSIBILITY.md).

## Future sound-output validation

| ID | Test | Expected evidence |
|---|---|---|
| T020 | Native rumble with optional local tone | Tone timing follows the bounded vibration envelope; no microphone/input capture |
| T021 | Volume, mute and output profiles | Independent volume; vibration-only, paired and permitted sound-only modes; no unwanted sound on mute |
| T022 | Explicit named cue where supported | Correct local tone selected, no false identification from raw rumble |
| T023 | Stop, timeout, disconnect, reset, fault | Sound AND vibration stop; no stale cue |
| T024 | Isolated speaker/driver evaluation | Qualified review of output level, fit, current, heat, sound quality and RF/tracking interference |

All planned, not implemented or tested. Do not add a speaker to the initial bench haptic prototype before separate review.
