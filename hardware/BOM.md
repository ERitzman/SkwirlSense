# Candidate bill of materials — not purchasing or assembly approval

| Item | Candidate / notes | Qty | Status |
|---|---|---:|---|
| MCU | ESP32-C3 SuperMini; verify regulator, dimensions and pinout | 1 | Proposed |
| Haptic driver | DRV2605L breakout (e.g. Adafruit) | 1 | Proposed |
| LRA | NFP-ELV080935; 0.9 Vrms AC, nominal 170 Hz | 1 | Proposed |
| Bench power | Regulated current-limited supply, appropriate to board specifications | 1 | Required for prototype |
| Measurement | Multimeter, suitable oscilloscope/probes, current and temperature measurement | As needed | Required for electrical validation |
| Interconnect | Insulated bench wiring and suitable connectors | As needed | TBD after schematic |
| Mechanical | Nonconductive reversible holder, suitable coupling/isolation material | TBD | Evaluate |
| Internal power | Protection/regulation/power-path components | TBD | Not designed |
| Mouse | Redragon M991-RGB exact hardware revision to be confirmed | 1 | Reference target |

The original approximately $16 parts estimate omitted a validated haptic driver, power system, test equipment and shipping. Do not treat that as a budget or use it to order parts. Obtain current prices and qualified power review before purchase.

Vendor information: [NFP actuator](https://nfpmotor.com/8mm-x-9mm-rectangular-linear-resonant-actuator-model-nfp-elv080935-using-for-wearable-device-haptic-feedback), [TI DRV2605L](https://www.ti.com/product/DRV2605L), [Adafruit breakout](https://learn.adafruit.com/adafruit-drv2605-haptic-controller-breakout), [ESP32-C3 SuperMini example board](https://protosupplies.com/product/esp32c3-supermini/). Links are research leads, not endorsements.

### Future optional sound output (excluded from initial BOM)

Candidate miniature sounder/piezo or suitably driven miniature speaker plus appropriate driver; exact components, dimensions, power, acoustic limits and fitment TBD after review. No microphone or audio capture hardware. Do not purchase or wire against this exploratory entry.
