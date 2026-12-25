# Hardware plan and safety

**NOT a build guide.** No schematic, battery tap, production PCB, firmware, thermal limit or fitment is validated. Do not wire an actuator to the mouse or lithium battery using this document. Work on an isolated low-voltage bench prototype before any mouse alteration.

## Candidate components and why

- ESP32-C3 SuperMini (board revision and regulator documentation TBD).
- DRV2605L breakout: dedicated differential haptic output and LRA resonance tracking. Select the LRA mode, rated voltage, overdrive/clamp and calibration using manufacturer documentation and measured results; a breakout's default configuration must not be assumed safe.
- NFP-ELV080935 actuator: 8 × 9 × 3.5 mm, 170 ± 10 Hz resonance, 0.9 Vrms AC rated, 145 mA max from manufacturer listing. Verify exact part and electrical limits before energizing.
- Bench supply with suitable voltage, current limiting, insulated leads and appropriate instrumentation.

A single transistor switching a DC rail at 170 Hz is NOT equivalent to bipolar/differential AC drive. Full duty produces steady DC; the previous 2N2222/series resistor/flyback proposal is not approved. Do not connect either LRA terminal to a fixed rail or ground when using a differential-output driver; use the reviewed driver manufacturer's design. Never apply a direct DC battery voltage to the LRA.

## Power review

Espressif's ESP32-C3 design guidance specifies a 3.3 V supply capable of at least 500 mA; this is supply capacity guidance, not constant consumption. Determine the complete load including radio peaks, driver, actuator, standby and original mouse electronics. Measure separately, then together only after review. No claim of a 1000 mAh battery, spare regulator capacity, 5 g total added mass or a fixed number of hours is verified.

- Identify actual mouse SKU/PCB revision, battery chemistry/capacity, protection circuit, regulator ratings and charger topology.
- Do not tap an unverified rail, directly feed a raw Li-ion cell into a 3.3 V pin, bypass protection, parallel power sources indiscriminately or backfeed through USB. A nominal 3.7 V cell is not a regulated 3.3 V supply.
- Preserve protection and charging functionality. Assess fault current, cable insulation, enclosure clearance, sleep and wake, and power-path isolation including USB programming.
- Stop if there is abnormal heat, odor, swelling, damaged wiring, resets or an unexpected supply drop. Never puncture, compress, solder directly to, or modify a battery cell.
- Have an appropriately qualified person review schematic, power sourcing and thermal behavior before internal installation. Keep an independent means of disconnecting the prototype power and never leave a prototype charging unattended.

## Mechanical and RF survey

No assumed empty palm cavity, screw count, antenna clearance or optical tracking immunity is accepted as fact. Obtain measurements/photos for the actual revision. Unpowered inspection only; avoid battery damage. Do not drill or mill the shell near the battery, electronics or sensor. Measure actuator placement, shell coupling, switch and wheel travel, insulation, sensor tracking under vibration, RF coexistence and total added mass. Temporary nonconductive reversible mounts should precede permanent modifications; do not block heat dissipation or antenna keep-out zones.

## Gate before internal installation

- Independent receiver and bench driver tested, including fail-off.
- Reviewed schematic, exact part/board revisions, current and thermal measurements.
- Confirmed mechanical fit and noninterference.
- Charging and sleep behavior evaluated with qualified review.
- Explicit approval to proceed with a specific reversible installation.

See [BOM](../hardware/BOM.md), [tests](TESTING.md), and [manufacturer references](REFERENCES.md).

## Optional audio output hardware (future variant)

A miniature sounder/piezo or suitably driven miniature speaker is an unselected candidate, not part of the initial haptic BOM. Do not assume it will fit or connect directly to an MCU pin. Evaluate transducer, appropriate driver, worst-case simultaneous demand, thermal and electrical constraints, sound level, shell acoustics, electromagnetic/RF interaction and tracking interference. No holes or internal installation without the hardware safety gates above. Prototype independently with conservative output and verify shutdown, mute and faults before integrating. No microphone is planned. See [audio output](AUDIO_OUTPUT.md).
