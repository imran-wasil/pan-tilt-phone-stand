# Pan-Tilt Phone Stand

> 🚧 **In progress.** The parts below are designed and this page grows as the build and testing move along.

A desk stand that holds a phone and turns it left-right and up-down with two small stepper motors. I steer it with a joystick on a 2-3 m cable. It's made for smooth video sweeps, overhead shots and time-lapses.

![The 8 parts designed so far: base, base lid, turntable, spacer, coupler, yoke arm, clamp spine and jaws](images/parts-overview.jpg)

*The parts designed so far, drawn from the print files. Each part is shown at its own scale.*

**When:** November 2026 to now
**Type:** Personal project, mechanical design, 3D printing and Arduino

## How it works

The stand has five main pieces, and the motors never carry the weight; bearings do.

- **Base:** a printed box that holds the electronics and the left-right motor
- **Turntable:** a round plate that spins on two bearings, so the motor only has to turn it
- **Two arms:** rise from the turntable. One holds the up-down motor and the other holds a bearing
- **Phone holder:** an adjustable printed frame with an open back for the camera. Sliding jaws set the width, a sliding stop sets the height, and foam fills the gap for thin phones
- **Controller:** a small printed box with the joystick, joined to the base by a cable

## Files

| Part | SolidWorks part (`cad/`) | Print file (`print-files/`) |
|---|---|---|
| Base | `StandBase.SLDPRT` | `StandBase.3mf` |
| Base lid | `BaseLid.SLDPRT` | `BaseLid.3mf` |
| Turntable | `Turntable_PhoneStand.SLDPRT` | `Turntable_PhoneStand.3MF` |
| Spacer | `Spacer_PhoneStand.SLDPRT` | `Spacer_PhoneStand.3MF` |
| Coupler | `PhoneStandCoupler.SLDPRT` | `PhoneStandCoupler.3mf` |
| Arms | `YolkArms_CameraProj.SLDPRT` | `YolkArms_CameraProj.3MF` |
| Phone holder spine | `ClampSpine_CameraProj.SLDPRT` | `ClampSpine_CameraProj.3mf` |
| Phone holder jaws | `Jaws_CameraProj.SLDPRT` | `Jaws_CameraProj.3MF` |

The `.SLDPRT` files open in SolidWorks. The `.3mf` files open in a 3D printing slicer. Parts are printed in PLA.

## Hardware

- Arduino Uno
- 2 × 28BYJ-48 stepper motors, each with its driver board
- Analog joystick
- 4 × 608 bearings (8 × 22 × 7 mm), two per turning axis
- M8 bolts, nuts and washers through the bearings on both turning axes
- M4 screws, nuts and washers for the motor mounts, lids and clamp jaws
- 5 V supply or battery for the motor drivers, or a USB power bank for outdoor use

## Wiring

| Connection | Goes to |
|---|---|
| Left-right driver IN1-IN4 | Uno pins 8, 9, 10, 11 |
| Up-down driver IN1-IN4 | Uno pins 4, 5, 6, 7 |
| Joystick X, Y, button | A0, A1, D2 |
| Joystick 5V, GND | Uno 5V, GND |
| Driver power | Battery or 5 V supply |
| Battery negative | Also to an Uno GND pin |

In the AccelStepper library the pin order is swapped: pins 8, 10, 9, 11 for the first motor and 4, 6, 5, 7 for the second.

## Build plan

Each step gets proven before the next one starts.

1. Test the motors: one motor, then the joystick, then the second motor
2. Print a test piece with different hole sizes to find the right fit for the bearings, bolts and motors
3. Measure the real parts and the phone (with its case) with calipers
4. Make the base and turntable, and test the left-right turning on its own
5. Add the arms and the up-down turning, and test with a phone-weight load
6. Make the phone holder, print a small slice first to check the fit, then balance the phone so its centre sits on the turning line
7. Make the joystick box and wire the cable
8. Close everything up and run the whole system

## How it will be tested

- Does it return to the same spot every time?
- How much does it wobble or play?
- How hot do the motors get?
- How long does the power last?
- What could go wrong (stalled motor, snagged cable, overheating), and what stops it?

## Coming next

A 60-second demo video, test results as charts, photos of failures and how they were fixed, and the parts cost.

## Skills

SolidWorks part design and design for 3D printing so far, with bearing and fastener layout, stepper motor control on Arduino and testing still to come.
