# RC car

A low-budget RC car with suspension and adjustable ride height, driven with a PS5 controller. This file lists only decisions that have been made, plus the current circuit draft.

## Design decisions

| Topic | Decision |
|---|---|
| Order of work | The car comes first. A drone follows later |
| Cost | Low budget. New features are added only if they cost little extra |
| Electronics | Should carry over to the drone where possible |
| Driving surface | Not limited to asphalt |
| Drive | Rear-wheel drive |
| Suspension | Yes, for smoother and safer driving |
| Ride height | Adjustable by hand for now |
| Design approach | Choose parts that can be bought first, then design the car around their real sizes |
| Construction | As much as possible is 3D printed. Bought metal parts are used where strength matters |
| Printer | Bambu Lab A1, 256 × 256 × 256 mm build volume |
| Control | PS5 controller |
| Temperature sensors | Small sensors that stick directly onto the parts to be measured |
| Video | Recorded and watched afterwards |

A dedicated radio is planned for later.

## Chosen parts

### Battery

Zeee 2S LiPo with a hard case, sold as a pack of two. The values come from the seller's listing.

| Property | Value |
|---|---|
| Voltage | 7.4 V (2S1P) |
| Capacity | 6200 mAh (45.88 Wh) |
| Continuous discharge rating | 80C |
| Size | 138 × 47 × 25 mm |
| Weight | 279 g |
| Plug | T-plug |

### Charger

SkyRC B6neo 2, already bought. It is powered by an existing 100 W USB-C charger. The values come from a shop listing.

| Property | Value |
|---|---|
| Batteries | LiPo, 1S to 6S |
| Maximum power over USB-C | 80 W |
| Maximum power over the DC input | 300 W |
| Maximum charge current | 15 A |
| Connection to the battery | XT60-to-T-plug adapter |

### Wheels

Pxyelec 1:10 off-road buggy wheels, a set of four tyres with rims. The front and rear wheels have different widths. The values come from the seller's listing.

| Property | Value |
|---|---|
| Diameter | 90 mm |
| Width, front | 34 mm |
| Width, rear | 41 mm |
| Mount | 12 mm hex |
| Axle hole | 4 mm |

## Circuit

This is a working draft and has not been built or tested. Of the parts shown, only the battery is chosen. The others, and the pins and component values, can still change.

![Power and control wiring](circuit/circuit-1-power-and-control.svg)

![Sensor board wiring](circuit/circuit-2-sensors.svg)

Unplug the battery before connecting USB.
