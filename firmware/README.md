# Firmware scaffold

No executable firmware supplied yet. Proposed modules: receiver/transport, report normalization, mixer, actuator driver, safety controller, diagnostics. First implement an ESP32-C3 receive-only bench logger with no actuator wired, using reviewed and pinned library versions. See [architecture](../docs/ARCHITECTURE.md), [references](../docs/REFERENCES.md) and [test plan](../docs/TESTING.md).

Expected upstream Arduino interfaces must be verified against the chosen release; do not assume setRumbleCallback(), begin(deviceName), poll() or old channel-based LEDC APIs exist. No sample should generate synthetic inputs, and no placeholder should be advertised as flashable firmware. Add build instructions and automated parser/state-machine tests with the first implementation PR.
