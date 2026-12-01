# EMG-Controlled Robotic Hand

A single-channel surface-EMG front end and Raspberry Pi Pico firmware that close a gripper in proportion to forearm muscle effort.

![EMG front end rev E, PCB top view](docs/images/pcb.png)

**Status:** rev E board built and hand-soldered; firmware flashed and USB telemetry verified on hardware. The analog front end has not yet been powered, so no EMG has been recorded from skin.

> **Safety.** This is an experimental device that puts electrodes on skin. It is not a medical device and must not be used for diagnosis or any clinical purpose. Use battery power only: the driven-right-leg circuit limits body current to under 5 µA only while nothing in the signal path is connected to mains, so run the host from its own battery whenever electrodes are worn.

## At a glance

| | |
|---|---|
| Signal chain | AD623 in-amp (x20.6), MCP6004 gain stage (x16), designed total gain about 330 |
| Resolution | 2.443 µV per ADC count, referred to skin |
| Sampling | 1 kHz on the RP2040 ADC, 442 Hz single-pole anti-alias filter |
| Board | 100 x 100 mm, 2 layers, all through-hole, KiCad, fabricated at JLCPCB |
| Firmware tests | 77 native tests pass (DSP, safety state machine, control law, protocol) |
| Telemetry (bring-up gate 4) | 10 s capture: 499 frames at 49.87 frames/s, 997.4 Hz sample rate, 0 CRC errors, 0 drops |

Several fitted resistors differ from the schematic (R5 = 10k, R6 = 3.3k, R11 = R12 = 100k, R13 = 3.3M, R14 = 470k), giving a fitted gain of about 227. The servo section (J5 to J10, C8) is unpopulated and C3 is not yet fitted.

## How it works

- The electrode signal is amplified in two stages, with driven-right-leg mains rejection and a VMID reference.
- The Pico samples at 1 kHz, applies a 20 Hz high-pass filter and 50/100/150 Hz notches, then rectifies and takes a 200 ms RMS envelope.
- Contraction strength maps continuously onto grip aperture, with a slew limit. There is no gesture classifier or ML model; one channel measures effort, not posture.
- A safety state machine (INIT, IDLE, ACTIVE, HOLD, FAULT, latched ESTOP) watches for saturation, flat-line, DC drift and stale data, and releases the grip on a sustained fault.
- The whole control loop runs on the Pico. The host (a Mac or a Pi 5 over USB) only plots, calibrates and logs, so unplugging it does not stop the gripper.

<details>
<summary><b>Schematic</b></summary>

![EMG front end schematic](docs/images/schematic.png)

Design constraints and the gain derivation are in [board/revd/constraints.md](board/revd/constraints.md).

</details>

## Repository layout

| Path | Contents |
|---|---|
| [board/revd](board/revd) | Rev E KiCad sources, gerbers, [constraints](board/revd/constraints.md), [fab notes](board/revd/fab.md) and [bring-up](board/revd/bringup.md). The folder is named `revd` for historical reasons |
| [firmware/pico_emg](firmware/pico_emg) | RP2040 firmware: header-only DSP, safety state machine, control law, PICO1 telemetry, native tests |
| [host](host) | USB observer for plotting, calibration and logging; not in the control loop |
| [tests](tests) | Host tests, including wire-format parity against the firmware |
| [docs/wiring](docs/wiring) | LaTeX wiring and connection guide |

The 3D-printable gripper CAD is being reworked and will be added later.

## Getting started

```bash
# Firmware (PlatformIO)
cd firmware/pico_emg
pio run -e pico            # builds firmware.uf2
./test/run_tests.sh        # 77 native logic tests

# Host tools, from the repository root
python3 -m pytest
python3 -m host.cli selftest             # no hardware needed
python3 -m host.cli --simulate monitor   # pipeline against simulated EMG
```

If you build the board, follow [bringup.md](board/revd/bringup.md) in order and stop at any failed gate. Stages 4 to 6 need the host running on battery. Next steps: connect the +/-9 V rails (check polarity first), check rails and VMID, fit C3, then stage 5 on battery.

## Licence

[MIT](LICENSE) © 2026 Paing Hein Htet.
