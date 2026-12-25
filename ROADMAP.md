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
