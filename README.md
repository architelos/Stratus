# Stratus

A custom, open source yet practical drone stack.\
Open sourced in the hope that it could serve as a stepping stone in someone else's journey!

> **Project status: Concluded / archived (December 2026)**
>
> Stratus has reached its end point. The Jett ESC (rev 3) spins motors! The Kite flight controller was fully designed but will not be fabricated. The design files, notes and lessons are left here as they are.

---

## Table of contents

- [ESC: Jett](#esc-jett)
- [FC: Kite](#fc-kite)
- [Debugging log](#debugging-log)
- [Lessons learned](#lessons-learned)
- [Future work](#future-work)
- [Acknowledgements](#acknowledgements-3)
- [License](#license)

---

## ESC (Jett)

<p align="center">
  <img src="images/jett_front.jpg" width="48%">
  <img src="images/jett_back.jpg" width="48%">
</p>

**Current revision:** 3\
**Status:** Concluded

### Specs

|                    |                                                    |
| ------------------ | -------------------------------------------------- |
| MCU                | STM32G071K(B/8)U(3/6)                              |
| Gate driver        | DRV8300DRGER                                       |
| Input              | 3S to 5S LiPo                                      |
| Continuous current | 25A, 30A peaks                                     |
| Current sensing    | High side hall effect sensor (ACS711)              |
| Firmware           | AM32                                               |

### Description

Built from the ground up to understand what is happening inside an ESC, rather than treating it as a black box. Jett uses industry standard AM32, and has hardware designed around being able to inspect, modify, and learn from the system.

**Power tree:** `VBAT → 10V buck (driving FETs) → 3.3V low-noise LDO`

### Revision history

#### Rev 1: hard short

The first board had a hard short on power-up and never got as far as switching a FET.

#### Rev 2: working motor, for a bit

Rev 2 spun a motor. Under switching, Miller turn on occurred, causing shoot through, which presented as audible tones even with motors disconnected.

▶️ [Video: rev 2 motor running](images/rev2-motor-running.mp4)

▶️ [Video: rev 2 shoot-through](images/rev2-shoot-through.mp4)

#### Rev 3: good spinning motor

Rev 3 spins motors cleanly.

![Rev 3 switching waveform](images/rev3-switching-waveform.png)

▶️ [Video: rev 3 motor running](images/rev3-motor-running.mp4)

#### Debugging log
| Symptom | Cause | Fix |
|---------|-------|-----|
| Shoot-through, supply hitting current limit | A lifted GLA pin on the DRV8300 left a low side gate floating | Reflow the driver pin |
| Motor won't start | A bad solder joint on a BEMF divider | Reflow the joint |
| Endless beeping, never arms | AM32 input protocol set to DShot while the Arduino was sending PWM | Set protocol to auto |
| No SWD connection at all | An STM32L431 was fitted instead of a G071, from an unlabelled parts bin | Remove it and fit the correct MCU |
| Unreliable behaviour from reused parts | Donor parts from rev 2 had been damaged | Use fresh parts |
| FETs killed during probing | A probe slipped near the bootstrap capacitors, before the bulk cap and TVS existed | Added 1000µF bulk + TVS on VBAT |
| Buzzing, shoot-through, then a 0.2Ω short on the 10V rail | A damaged DRV8300 caused shoot-through, which killed the shared 10V buck | Found by lifting and replacing parts one at a time until the short moved |

---

## FC (Kite)

<p align="center">
  <img src="images/kite_front.jpg" width="48%">
  <img src="images/kite_back.jpg" width="48%">
</p>

**Current revision:** 1\
**Status:** Concluded; not fabricated

### Specs

|                    |                                                    |
| ------------------ | -------------------------------------------------- |
| MCU                | RP2354A                                            |
| IMU                | LSM6DSK320X                                        |
| Input              | 3S to 4S LiPo                                      |
| BECs               | 5V → VTX + Camera; 3V3 → MCU + IMU                 |
| Storage            | MicroSD                                            |
| Firmware           | Betaflight                                         |

The flight controller completes the Stratus stack, with the same focus on practical hardware and understanding the underlying system.

Kite was waiting on Jett to be proven before going to fab. With the project concluded, the rev 1 design is published as is. It has not been built or tested, so treat it as a reference design rather than a known-good board.

---

## Lessons learned

### Rework

- **Measure before you rework.** Know what is actually wrong before heating anything.
- **Probe the pin or fillet, not the pad.** A pad can read fine while the pin above it is lifted.
- **Low side gate to phase reads about 3MΩ when healthy.** OL (open) means the gate is disconnected.
- **Continuity checks miss weak joints.** A joint can beep and still fail under load or heat.
- **Fit fresh parts once** rather than reheating the same part repeatedly.
- **Never power a channel with its driver removed.** The gates float.
- **Label your parts bins.** One unlabelled bin cost a whole debugging session.

### Design

- Shared rails on a multi-channel board mean one failure can cascade. Plan for isolation or at least easy rework.
- Test points matter more than you think when everything is QFN.

---

## Future work

Stratus is concluded. If it were ever revived, the plan would be:

- **A single, smaller ESC** instead of a 4-in-1, so one fault can't take out the others
- **Test points** for INH/INL, SWD and BEMF
- **Gate pulldown resistors**, so the FETs stay off if a gate is ever disconnected, and more margin against the Miller turn-on seen in rev 2

---

## Acknowledgements <3

Thank you to:
- **AlkaMotors**, **brushlesspower** for the endless patience and willingness to share experience.
- **anticitizen**, **Diamond Master** for design reviews and contributions.

This project would not have been possible without you!

---

## License

CERN-OHL-S-2.0, see [LICENSE](LICENSE).
