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
| Drivetrain | Driveshafts and differential are self-designed and 3D printed |
| Axles and steering rods | 3D printed |
| Suspension | Yes, for smoother and safer driving |
| Shock absorbers | Self-made. Only the springs are bought |
| Ride height | Adjustable by hand for now |
| Design approach | Choose parts that can be bought first, then design the car around their real sizes |
| Make or buy | Strong preference for building parts from scratch instead of buying them, wherever that is reasonable |
| Construction | As much as possible is 3D printed. Bought metal parts are used where strength matters |
| Printer | Bambu Lab A1, 256 × 256 × 256 mm build volume |
| Control | PS5 controller |
| Temperature sensors | Small sensors that stick directly onto the parts to be measured |
| Video | Recorded and watched afterwards |

A dedicated radio is planned for later.

## Chosen parts

- [Spec sheet](spec-sheet.md): the specs of each chosen part, and how well the parts fit together.
- [Parts inventory](inventory.md): quantities, and whether each part is owned, bought or chosen.

## Circuit

This is a working draft and has not been built or tested. Of the parts shown, only the motor and ESC are chosen. The battery is being replaced. The others, and the pins and component values, can still change.

![Power and control wiring](circuit/circuit-1-power-and-control.svg)

![Sensor board wiring](circuit/circuit-2-sensors.svg)

Unplug the battery before connecting USB.
