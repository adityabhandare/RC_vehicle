# RC car specifications

A rear-wheel-drive street car for smooth asphalt. Most parts are 3D printed, and it is driven with a PS5 controller.

**Parts come first.** The 3D model will be drawn around the real sizes of the chosen parts. Nothing here has been built or tested yet.

Last updated: 1 January 2027

## Scope

**Now:** PS5 controller, temperature and battery voltage sensors, and video that is recorded on the car and watched afterwards.

**Later:** live FPV video, a dedicated radio, live data on a phone and a wheel speed sensor.

New features are added only if they cost little on top of what is already there.

## Status

| Part | Status |
|---|---|
| Battery | **Chosen** |
| Control board | Suitable part found, not confirmed |
| Steering servo | Suitable part found, not confirmed |
| Motor and motor controller | Open, requirements set |
| Temperature sensors | Suitable part found, not confirmed |
| Circuit | Designed, not built |
| Charger | Open |
| Axles, bearings, pinion, screws | Open |
| Camera for recorded video | Open, options being compared |
| Live FPV and dedicated radio | Later |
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
| ESP32 development board | 30 pins, USB-C, CH340, pins soldered, pack of two. The second board is a spare | Must be the original ESP32, because the PS5 controller needs Bluetooth Classic. The S3 and C3 do not have it |
| MF52D temperature sensors, pack of 10 | NTC bead, 1%, PVC wire, 5 with B value 3435 and 5 with 3950, €5.29 | Use three of the 10 kΩ, B 3435 ones. See [Temperature monitoring](#temperature-monitoring) |
| 996R servo | 4.8 to 6 V, 13 kg·cm and 1.3 A stall at 6 V, 0.15 s/60°, 500 to 2500 µs | One is needed |

## Open parts

These are requirements, not choices.

| Part | Must match |
|---|---|
| Motor and controller set | See [Motor and controller set](#motor-and-controller-set) |
| Sensor parts | Resistors (1%): three 4.7 kΩ, one 100 kΩ, one 33 kΩ. Four 100 nF ceramic capacitors, small perfboard, polyimide (Kapton) tape, thermal paste, thin silicone wire, heat-shrink tube |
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

## Circuit

These diagrams are a design and have not been built yet. Dashed boxes are parts that have not been chosen.

![Power and control wiring](circuit/circuit-1-power-and-control.svg)

![Sensor board wiring](circuit/circuit-2-sensors.svg)

| ESP32 pin | Connected to |
|---|---|
| VIN | 5 to 6 V output (BEC) of the motor controller |
| GND | Shared minus of all parts |
| 3V3 | Supply of the sensor board only |
| D19 | Motor controller signal |
| D18 | Steering servo signal |
| D32, D33, D34 | Motor, motor controller and battery temperature |
| D35 | Battery voltage |

The camera board is connected only to the 5 to 6 V output and GND.

- Unplug the battery before connecting USB. Espressif warns that [using two supplies at once](https://documentation.espressif.com/esp-dev-kits/en/latest/esp32/esp32-devkitc/user_guide.html) can damage the board.
- The large capacitor has a plus and a minus side. Connecting it the wrong way round destroys it.
- The chosen motor controller's output must be 5 to 6 V. Measure it with a multimeter before connecting the ESP32.
- Check the order of plus, minus and signal on the controller's cable before connecting it.

## Recorded video

The video is recorded and watched afterwards. No option has been chosen yet. The car is not meant to be driven by camera.

| Option | Added cost | Verdict |
|---|---|---|
| ESP32-CAM board with a USB programmer and a 32 GB microSD card | About €18 | Proposed. Cheapest option to buy, small, powered by the car |
| Analog 5.8 GHz camera on the car and a USB receiver on an Android phone | About €65 | Being considered. The phone shows the picture live and an app records it. Could be reused for live FPV later |
| Mini camera with its own battery (SQ11 type) and a microSD card | About €23 | Simplest, with no wiring. Sold as 1080p at 15 fps or 720p at 30 fps |
| Android phone in a printed holder | €0 | Probably the best picture, but adds roughly 200 g and can break in a crash |

Price basis: [ESP32-CAM with programmer](https://www.berrybase.de/en/berrybase-esp32-cam-dev-board-ov2640-kamera-usb-zu-seriell-modul-wifi-bt-usb) €9.90, out of stock on 1 January 2027, [mini camera](https://geizhals.de/sq11-mini-dv-camera-verschiedene-farben-a2432737.html) €16.49, and 32 GB cards from about €6 to €9. The analog option is an estimate for the camera (€32), a 5 V converter (€5) and the receiver (€27). Shipping is not included.

### Analog camera and USB receiver

- **Phone:** the receiver needs an Android phone that supports USB OTG.
- **Recording:** the video is saved on the phone, so it has gaps wherever the radio link drops out.
- **Power:** most of these cameras need 5 V. Use a separate 5 V converter on the battery, and never connect the camera straight to the battery.
- **Legal limit:** Germany allows [at most 25 mW EIRP from 5725 to 5875 MHz](https://www.bundesnetzagentur.de/DE/Fachthemen/Telekommunikation/Frequenzen/Allgemeinzuteilungen/_DL/vfg91_2025.pdf?__blob=publicationFile&v=3) without an individual licence. Choose a camera with a 25 mW setting and a CE mark.

The circuit diagram shows the ESP32-CAM. It must be changed if this option is chosen.

### ESP32-CAM setup

- **Software:** the free [ESP32-CAM-VideoCam](https://github.com/jameszah/ESP32-CAM-Video-Recorder-junior) starts recording when it gets power.
- **Picture:** its author reports 1280 × 720 at 12.5 frames per second or 800 × 600 at 25. Start with 800 × 600, because it looks smoother from a moving car.
- **Storage:** about 1.5 GB per 30 minutes at that setting, so a 32 GB card holds roughly 10 hours.
- **Wi-Fi off:** record without Wi-Fi, so that the camera does not disturb the PS5 controller.
- **File length:** use files of one minute. Unplugging the battery leaves the last file incomplete.
- **Mounting:** point it forward in a printed holder with soft TPU, because vibration blurs the picture.

Expect simple picture quality without image stabilisation. Avoid filming recognisable people without their consent.

## Sensor data

- **While driving:** warnings come through the PS5 controller's light and vibration.
- **Saved data:** the ESP32 keeps temperatures, battery voltage, throttle and signal losses in memory. It writes them to its own storage when the car stands still, so that saving never delays the controls.
- **Afterwards:** once the car is parked and the PS5 controller is disconnected, the ESP32 can open its own Wi-Fi. A phone then shows the data in its browser.

Wi-Fi stays off while driving. Each ESP32 has one radio, and Espressif lists a [phone connected to its Wi-Fi alongside Classic Bluetooth](https://docs.espressif.com/projects/esp-idf/en/v5.3.3/esp32/api-guides/coexist.html) as supported but with unstable performance. The second ESP32 board is a spare and could send live data later.

### Battery voltage

A 100 kΩ and a 33 kΩ resistor reduce 8.4 V to about 2.1 V, which the ESP32 can measure. Without calibration the error can be about 0.25 V, so compare the reading with a multimeter once and correct it in the program.

Proposed limits are a warning at 7.2 V and a motor stop at 6.8 V. The motor controller's own cut-off and the plug-in battery alarm stay in use.

## Temperature monitoring

Three sensors measure the motor, the motor controller and the battery. The ESP32 warns the driver and stops the motor if one gets too hot. The sensors and limits are proposals and have not been tested.

### Sensor

Three small NTC thermistors, 10 kΩ at 25 °C, taped directly onto the parts. A thermistor is a resistor whose value falls as it gets warmer.

| Type | Verdict |
|---|---|
| MF52D bead with PVC wire | Suitable part found. It is cheap and already has insulated wires. The bead is [about 3.5 mm thick](https://www.mcnicsensor.com/10k-b3435-mf52d-ntc-thermistor-datasheet/), so it touches the surface less well and reacts more slowly than a flat film |
| Flat film, such as MF55 or the [Semitec 103JT](https://xonstorage.blob.core.windows.net/pdf/semitec_103jt025_apr22_xonlink.pdf) | Also works, with better contact. Its bare leads are more delicate |

Manufacturers give different upper limits for MF52D sensors, [105 °C](https://www.mcnicsensor.com/mf52d-epoxy-ntc-thermistor/) being the lowest found. The seller's own limit was not visible. All stop limits below stay well under that.

The mixed pack probably contains 10 kΩ sensors with B 3435 and 100 kΩ sensors with B 3950. Check each one with a multimeter at room temperature: about 10 kΩ is right, and about 100 kΩ is the wrong type. If all ten show 10 kΩ and are not labelled, hold the bead in ice water and keep the bare wire ends dry. B 3435 shows about 29 kΩ, and B 3950 about 34 kΩ.

The **B value** describes how the resistance changes with temperature, and the program must use the value of the sensor that was bought. If a 3435 K sensor is read as 3950 K, a real 70 °C shows as about 63 °C.

K-type thermocouples are the alternative. They cope with far higher temperatures, but each one needs its own amplifier board.

### Placement and limits

| Location | Where to stick it | Warn at | Stop motor at | Basis |
|---|---|---|---|---|
| Motor | On the metal can near the mount, clear of the gears | 50 °C | 60 °C | The PETG mount softens at roughly 75 to 80 °C, before the motor itself is at risk |
| Motor controller | On the case or the side of the heatsink, without covering the fan or fins | 65 °C | 75 °C | Hobbywing says to stop using one of its [controllers](https://www.hobbywing.com/en/uploads/file/20231109/285dfb08a60eebbb987bd2379c88bd07.pdf) above 90 °C on the outside. Use the chosen controller's own limit if it is lower |
| Battery | On the flat side of the hard case | 45 °C | 50 °C | Cautious choice. No discharge limit was found for this battery. Zeee's [charging limit](https://zeeebattery.com/pages/battery-safety-information) is 120 °F (about 49 °C) |

The sensors measure the surface, so the inside is hotter. A bead can also read a few degrees below the surface it touches. The limits leave room for both and should be adjusted after the first test drives.

### Attaching the sensors

1. Clean the surface with isopropyl alcohol and let it dry.
2. Put a small dab of thermal paste under the bead, lay the sensor flat and cover it with polyimide tape. Keep the paste off the area where the tape sticks. [3M's version](https://multimedia.3m.com/mws/media/136011O/3m-polyimide-film-tape-5413-tds.pdf) uses a silicone adhesive and is listed up to 260 °C. On the motor, wrap the tape once around the can.
3. Lead the PVC wire away from the motor rather than along the can, because PVC softens when hot.
4. Fix the cable separately, 2 to 3 cm from the sensor, so that vibration does not pull on it.
5. Do not clamp the sensor head or bend the wires right next to it.
6. When soldering longer wires on, use silicone wire and insulate both joints with heat-shrink tube.

Ordinary household tape is not suitable for the motor.

### Wiring

Each sensor has its own pin and forms a voltage divider with one resistor:

`3V3 -> 4.7 kΩ resistor -> ESP32 pin -> sensor -> GND`

A 100 nF capacitor goes from each ESP32 pin to GND, close to the board. Thermistors have no polarity, so the two wires can be swapped.

| Connection | ESP32 pin |
|---|---|
| Motor sensor | GPIO32 (D32) |
| Motor controller sensor | GPIO33 (D33) |
| Battery sensor | GPIO34 (D34) |

The [circuit diagram](#circuit) shows all connections.

The three sensor pins belong to the ESP32's [first analog converter](https://docs.espressif.com/projects/esp-idf/en/v5.3.3/esp32/api-reference/peripherals/gpio.html), which does not conflict with its Wi-Fi. Never connect these pins to 5 V or to the battery. Keep the sensor cables away from the three motor wires.

### Accuracy

Expect roughly ±3 to 4 °C at 50 to 70 °C. This is a calculation that assumes a 60 mV error in the ESP32's analog input, plus the sensor's own tolerance. It is enough for a warning, but not for precise measurements.

- The program uses the chip's [factory calibration](https://docs.espressif.com/projects/esp-idf/en/v4.4.8/esp32/api-reference/peripherals/adc.html) and averages 64 readings.
- The 4.7 kΩ resistor was chosen for the best accuracy near the limits. Readings below about 20 °C are less accurate.
- Before the first drive, all three sensors should agree with a room thermometer to within about 4 °C.

### Behaviour

| State | Car | PS5 controller |
|---|---|---|
| Normal | Drives normally | Green light |
| Warning | Speed is reduced | Orange light and short vibration |
| Too hot | Motor stops until the part is 5 °C below its warning limit, steering still works | Red light and long vibration |
| Sensor fault | Crawling speed only | Flashing orange light |

[Bluepad32](https://bluepad32.readthedocs.io/en/latest/supported_gamepads/) supports the vibration and light of the PS5 controller. Temperatures are read about once per second, and reading them must never delay the signal-loss cut-off.

### Sensor faults

| Fault | How the program notices | Reliability |
|---|---|---|
| Broken wire | Pin voltage above about 3.1 V | Good |
| Short circuit | Pin voltage below about 0.1 V | Good |
| Sensor came off but still works | Reading drops by more than 10 °C within 5 seconds, or the motor shows no warming after 2 minutes of driving | Limited, needs tuning |

A sensor that has come off reads air temperature, which looks safe. Check by hand that all three are firmly attached before every drive.

### Limits of this system

- Stopping the motor does not disconnect the battery. If something smokes or the battery swells, move away and only unplug it if that is safe.
- The sensors do not work while the battery is charging outside the car.
- The battery sensor must be moved when the two batteries are swapped, or each battery needs its own sensor and a small plug.
- The motor controller's own overheating protection stays in use.

### Effect on the 3D design

- A pocket about 5 mm deep for the bead in the battery bay, so that the battery does not press on it. A flat film sensor would need only about 1 mm.
- An opening of about 6 mm in the motor mount, so that the bead and tape fit on the can.
- Small anchor points for the cables near each sensor.
- A forward-facing camera holder with soft TPU and access to the microSD card.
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
