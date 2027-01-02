# Spec sheet

Specs of the parts chosen for the [RC car](README.md), and how well they fit together. The [parts inventory](inventory.md) shows what has been bought.

Values come from the sellers' listings unless a source is linked. Values marked "calculated" are worked out from those. Nothing has been measured yet.

## Overview

| Part | Model | Key specs |
|---|---|---|
| [Battery](#battery) | Zeee 2S LiPo, hard case | 7.4 V, 6200 mAh, T-plug |
| [Battery charger](#battery-charger) | SkyRC B6neo 2 | 1S to 6S, 80 W over USB-C |
| [Motor](#motor) | 550 brushed, 21T | 91 W maximum output, 12,900 rpm unloaded |
| [Motor controller (ESC)](#motor-controller-esc) | Hobbywing QuicRun 1060, T-plug version | 60 A, 2S to 3S, 6 V 3 A output |
| [Wheels](#wheels) | Pxyelec 1:10 buggy set | 90 mm, 12 mm hex |
| [Ball bearings](#ball-bearings) | MR105 | 5 × 10 × 4 mm |
| [Threaded inserts](#threaded-inserts) | ruthex RX-M3x5.7 | M3, 5.7 mm long |
| [Screws and nuts](#screws-and-nuts) | 500-piece M3 set | 6 to 20 mm long |

## Compatibility

### Needs attention

| Parts | Issue | What to do |
|---|---|---|
| Bearings and wheels | The bearings have a 5 mm hole, the wheels a 4 mm axle hole | Use axles that are 5 mm thick at the bearings with an M4 thread at the wheel, or drill the wheels to 5 mm |
| Charger and battery | The battery has a T-plug. The charger's output is probably XT60, but no source for this model confirms it | Check the charger's output, then buy the matching adapter |
| Charger and battery balance plug | The type of balance plug is not confirmed on either side | Compare both when they arrive |
| Motor and ESC plugs | The ESC has 4 mm sockets. The size of the motor's plugs is not known | Compare them, and solder on 4 mm plugs if needed |
| Motor and 3S batteries | The ESC accepts 3S, but the motor is rated for 8.4 V at most | Use 2S batteries only |
| ESC and LiPo battery | The ESC has a jumper for the battery type | Set it to LiPo before the first drive |

### Fits

| Parts | Why |
|---|---|
| Battery and ESC | Both have a T-plug, and the ESC accepts 2S |
| Battery and motor | A full 2S battery has 8.4 V, which is the motor's upper limit |
| Motor and ESC | The ESC allows 550 motors from 12T on 2S. The motor's blocked current is 48.3 A, or about 55 A on a full battery (calculated). The ESC is rated for 60 A |
| Charger and battery | Charging at 6.2 A, the battery's 1C rate, needs about 52 W (calculated). The charger can use up to 80 W over USB-C |
| Screws and inserts | Both are M3 |

### Requirements for parts still to be chosen

| Part | Must have |
|---|---|
| ESP32 board | An original ESP32, not an S3 or C3, which work with only some controllers ([Bluepad32](https://github.com/ricardoquesada/bluepad32)). Its supply input must accept the ESC's 6 V |
| Servo | Must run on 6 V. Together, the servo, ESP32 and other electronics may draw 3 A at most |
| Wheel hexes | 12 mm, with a hole that fits the axle |

## Battery

Zeee 2S LiPo with a hard case, sold as a pack of two.

| Property | Value |
|---|---|
| Voltage | 7.4 V (2S1P), 8.4 V when full |
| Capacity | 6200 mAh (45.88 Wh) |
| Continuous discharge rating | 80C |
| Highest charge current | 6.2 A (1C) |
| Size | 138 × 47 × 25 mm |
| Weight | 279 g each |
| Plug | T-plug |

## Battery charger

SkyRC B6neo 2, powered by an existing 100 W USB-C charger. Source: [Robitronic](https://shop.robitronic.com/en/skyrc-b6neo-2-smart-dc-charger-grey-sk100225-02).

| Property | Value |
|---|---|
| Batteries | LiPo, LiHV, LiFe and Li-ion 1S to 6S, NiMH and NiCd 1 to 15 cells, lead 3 or 6 cells |
| Maximum power over USB-C | 80 W, at 12 to 20 V |
| Maximum power over the DC input | 300 W, at 7 to 28 V |
| Charge current | 0.2 to 15 A |
| Size | 70 × 50 × 31 mm |
| Weight | 82 g |

## Motor

550 brushed motor, 21T.

| Property | Value |
|---|---|
| Voltage | 6 to 8.4 V |
| Temperature range | −10 to 65 °C |
| Shaft | 3.17 mm |
| Recommended ESC | 60 A |
| Intended use | 1:10 crawler |

| | No load | Best efficiency | Maximum power | Blocked |
|---|---|---|---|---|
| Current | 1.0 A | 7 A | 24.7 A | 48.3 A |
| Speed | 12,900 rpm | 11,300 rpm | 6,450 rpm | 0 rpm |
| Torque | – | 350 g·cm (0.034 Nm) | 1,370 g·cm (0.134 Nm) | 2,370 g·cm (0.232 Nm) |
| Power output | 0 W | 40 W | 91 W | 0 W |
| Efficiency | – | 77 % | 49.5 % | 0 % |
| Power consumption (calculated) | 7 W | 52 W | 183 W | 357 W |

The seller does not state the test voltage. The figures match 7.4 V, which the calculated row uses. At maximum power, about half of the power becomes heat. A blocked motor turns all of it into heat, so stop the motor at once if the wheels are stuck.

Not listed: length, weight, mounting holes and plug size.

## Motor controller (ESC)

Hobbywing QuicRun 1060 for brushed motors, T-plug version. Source: [Hobbywing](https://hobbywing.com/en/products/quicrun-wp-1060-brushed55), except the battery plug.

| Property | Value |
|---|---|
| Current | 60 A continuous, 360 A peak |
| Battery | 2S to 3S LiPo |
| Motor limit on 2S | 540 or 550 size, 12T or more |
| Output for the ESP32 and servo | 6 V, 3 A |
| Battery plug | T-plug |
| Motor connectors | 4 mm bullet sockets |
| Settings | Jumpers |
| Size | 36.5 × 32 × 18 mm |
| Weight | 39 g |

## Wheels

Pxyelec 1:10 off-road buggy wheels, a set of four tyres with rims. The front and rear wheels have different widths, so they cannot be swapped.

| Property | Value |
|---|---|
| Diameter | 90 mm |
| Width, front | 34 mm |
| Width, rear | 41 mm |
| Rim diameter | 55.5 mm |
| Mount | 12 mm hex |
| Axle hole | 4 mm |

## Ball bearings

MR105 ball bearings, double shielded, a pack of 20.

| Property | Value |
|---|---|
| Inner diameter | 5 mm |
| Outer diameter | 10 mm |
| Width | 4 mm |

## Threaded inserts

ruthex RX-M3x5.7 brass inserts, a pack of 100, pressed into printed parts with heat. Source for the sizes: [3DJake](https://3djake.com/ruthex/threaded-insert-m3-100-pieces).

| Property | Value |
|---|---|
| Thread | M3 |
| Length | 5.7 mm |
| Largest outer diameter | 4.6 mm |
| Minimum wall around the insert | 1.6 mm |

## Screws and nuts

Hex socket head screws, grade 12.9, with plain nuts. The [inventory](inventory.md#m3-screw-and-nut-set) lists the quantities.

| Property | Value |
|---|---|
| Thread | M3 |
| Lengths | 6, 8, 10, 12, 16 and 20 mm |
