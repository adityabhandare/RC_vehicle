# RC car specifications

A rear-wheel-drive street car for smooth asphalt. Most parts are 3D printed, and it is driven with a PS5 controller.

**Parts come first.** The 3D model will be drawn around the real sizes of the chosen parts. Nothing here has been built or tested yet.

Last updated: 1 January 2027

## Status

| Part | Status |
|---|---|
| Battery | **Chosen** |
| Control board | Suitable part found, not confirmed |
| Steering servo | Suitable part found, not confirmed |
| Motor and motor controller | Open |
| Charger | Open |
| Axles, bearings, pinion, screws | Open |
| FPV camera | Open, optional |
| 3D design | On hold until the parts are chosen |

## Fixed requirements

| Item | Value |
|---|---|
| Printer | Bambu Lab A1, 256 × 256 × 256 mm build volume |
| Driving surface | Mostly smooth asphalt |
| Control | PS5 DualSense controller over Bluetooth |
| Cost | As low as practical |

## Chosen parts

### Battery

Zeee 2S LiPo, hard case, sold as a pack of two. All values come from the seller's listing and have not been measured.

| Property | Value |
|---|---|
| Nominal voltage | 7.4 V (2S1P), 8.4 V fully charged |
| Capacity | 6200 mAh, 45.88 Wh |
| Stated continuous rating | 80C |
| Size | 138 × 47 × 25 mm |
| Weight | 279 g |
| Main plug | T-plug (Deans style) |
| Price seen | €39.15 for two |

What this choice means for the other parts:

- The motor controller must support 2S LiPo and have a T-plug, or be fitted with one.
- The charger must have a 2S LiPo balance mode. Check the balance plug type on the battery.
- The battery bay needs clearance around 138 × 47 × 25 mm and room for the cables at one end. Measure the real battery before finalising it.
- The 80C figure is a seller's claim. Do not use it to size wires or fuses.

## Suitable parts, not confirmed

Values come from the sellers' listings.

| Part | Listing values | Note |
|---|---|---|
| ESP32 development board | 30 pins, USB-C, CH340, pins soldered | Must be the original ESP32, because the PS5 controller needs Bluetooth Classic. The S3 and C3 do not have it |
| 996R servo | 4.8 to 6 V, 13 kg·cm and 1.3 A stall at 6 V, 0.15 s/60°, 500 to 2500 µs | One is needed |

## Open parts

These are requirements, not choices.

| Part | Must match |
|---|---|
| Motor and controller set | Proposed: brushless, 3650 size, 3000 to 3500 KV, 60 A, 2S LiPo, 3.17 mm shaft, reverse, low-voltage cut-off, 5 to 6 V output at 3 A |
| Charger | 2S LiPo balance charger with CE mark |
| Motor pinion | 3.17 mm bore, module 0.8 or 32 DP, 12 to 15 teeth, steel |
| Rear axle | M8 threaded rod, class 8.8 if available |
| Front axles | Two M8 × 60 bolts, class 8.8 |
| Bearings | 608ZZ, 8 × 22 × 7 mm |
| Small parts | M8 lock nuts and washers, M3 screw set, 1000 µF capacitor (10 V or more), LiPo voltage alarm |

## Design targets

These are calculations or proposals, not test results.

| Item | Target | Basis |
|---|---|---|
| Gear ratio | About 8:1 | 3000 to 3500 KV motor on 2S with 65 mm wheels |
| Top speed at full throttle | About 25 to 30 km/h | Calculated, low confidence |
| First speed cap in the program | About 15 km/h | Short, unproven controller range |
| Signal-loss cut-off | Motor stops after 0.5 s without data | Proposed |

## Safety notes

- Test the signal-loss cut-off with the wheels off the ground before the first drive.
- Charge the battery with a LiPo balance charger, and do not leave it unattended.
- Unplug the battery before touching the gears.
- PETG softens at roughly 75 to 80 °C, so check the motor temperature after short runs.
