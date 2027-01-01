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
| Motor and motor controller | Open, requirements set |
| Temperature sensors | Planned, sensor type proposed |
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
| Motor and controller set | See [Motor and controller set](#motor-and-controller-set) |
| Temperature sensors | Three DS18B20 waterproof probes with 1 m cable, and one 4.7 kΩ resistor |
| Charger | 2S LiPo balance charger with CE mark |
| Motor pinion | 3.17 mm bore, module 0.8 or 32 DP, 12 to 15 teeth, steel |
| Rear axle | M8 threaded rod, class 8.8 if available |
| Front axles | Two M8 × 60 bolts, class 8.8 |
| Bearings | 608ZZ, 8 × 22 × 7 mm |
| Small parts | M8 lock nuts and washers, M3 screw set, 1000 µF capacitor (10 V or more), LiPo voltage alarm |

### Motor and controller set

No set has been chosen yet. It must meet these requirements:

| Property | Requirement |
|---|---|
| Motor type | Brushless, sensorless, 4-pole, 3650 size (about 36 mm diameter, 50 mm long) |
| Motor speed rating | 3000 to 3500 KV |
| Motor shaft | 3.17 mm |
| Controller | Brushless car ESC, 60 A, with reverse and low-voltage cut-off |
| Battery support | 2S LiPo |
| Battery plug | T-plug |
| Output for the board and servo (BEC) | 5 to 6 V, at least 3 A |

"Sensorless" refers to the motor's position sensor. It has nothing to do with the temperature sensors below.

## Temperature monitoring

Three sensors measure the motor, the motor controller and the battery. The ESP32 warns the driver and stops the motor if one gets too hot. The sensors and limits are proposals and have not been tested.

### Sensor

DS18B20 digital sensor in a 6 × 45 mm steel probe with a 1 m cable. According to its [datasheet](https://www.analog.com/en/products/ds18b20.html), it measures -55 to +125 °C and is accurate to ±0.5 °C between -10 and +85 °C. Several sensors can share one data pin, because each has its own address.

### Placement and limits

| Location | How it is attached | Warn at | Stop motor at | Basis |
|---|---|---|---|---|
| Motor | Along the metal can near the mount, with a thermal pad and heat-resistant tape or a clip, clear of the gears | 60 °C | 70 °C | The PETG mount softens at roughly 75 to 80 °C, before the motor itself is at risk |
| Motor controller | Against the heatsink or case, without blocking the fan | 70 °C | 80 °C | Hobbywing says to stop using one of its [controllers](https://www.hobbywing.com/en/uploads/file/20231109/285dfb08a60eebbb987bd2379c88bd07.pdf) above 90 °C on the outside. Use the chosen controller's own limit if it is lower |
| Battery | Flat against the hard case, held by the battery strap, never pierced or glued | 45 °C | 50 °C | Cautious choice. No discharge limit was found for this battery. Zeee's [charging limit](https://zeeebattery.com/pages/battery-safety-information) is 120 °F (about 49 °C) |

The probes measure the outside, so the inside is hotter and the reading lags behind. The limits are set low for that reason and should be adjusted after the first test drives.

### Wiring

Proposed pins on the 30-pin ESP32 board:

| Connection | ESP32 pin |
|---|---|
| Data wire of all three sensors | GPIO4 (D4) |
| Supply of all three sensors (usually red) | 3V3 |
| Ground of all three sensors (usually black, sometimes green) | GND |
| 4.7 kΩ resistor, one in total | Between D4 and 3V3 |
| Steering servo signal | GPIO18 (D18) |
| Motor controller signal | GPIO19 (D19) |

Check the wire colours against the seller's page before connecting. These pins avoid the ESP32's [boot, flash and input-only pins](https://docs.espressif.com/projects/esp-idf/en/v5.3.3/esp32/api-reference/peripherals/gpio.html). Keep the sensor cables away from the three motor wires.

### Behaviour

| State | Car | PS5 controller |
|---|---|---|
| Normal | Drives normally | Green light |
| Warning | Speed is reduced | Orange light and short vibration |
| Too hot | Motor stops until the part is 10 °C below its warning limit, steering still works | Red light and long vibration |
| Sensor missing or faulty | Crawling speed only | Flashing orange light |

[Bluepad32](https://bluepad32.readthedocs.io/en/latest/supported_gamepads/) supports the vibration and light of the PS5 controller. Temperatures are read about once per second in the background, so that reading them never delays the signal-loss cut-off.

### Limits of this system

- Stopping the motor does not disconnect the battery. If something smokes or the battery swells, move away and only unplug it if that is safe.
- The sensors do not work while the battery is charging outside the car.
- The motor controller's own overheating protection stays in use.

### Effect on the 3D design

- A clip for the motor probe and one for the controller probe.
- A shallow groove for the probe in the battery bay, about 6 mm deep, in addition to the battery's own space.
- A cable channel from all three places to the ESP32, away from the gears and motor wires.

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
- PETG softens at roughly 75 to 80 °C, so check the motor by hand after short runs until the temperature sensors are tested.
