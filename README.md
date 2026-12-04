# Embedded Software Collection

Bare-metal C++11 drivers for 32-bit microcontrollers, written in 2018 using the layered architecture
from Christopher Kormanyos' book *Real-Time C++* and its
[real-time-cpp](https://github.com/ckormanyos/real-time-cpp) project. It takes the AVR practice of
[real-time-cpp-practice](https://github.com/jmgomez-IAA/real-time-cpp-practice) to two new targets:
an ARM Cortex-M4 (Microchip/Atmel SAM4S) and a space-grade SPARC LEON3 (Frontgrade Gaisler GR712RC).

> Learning and prototyping code from 2018, kept as a record. It is not maintained.

## Branches

Each target lives in its own branch. `master` only holds the common skeleton and a first GPIO (PIO)
driver.

| Branch | Board | What is there |
|---|---|---|
| [`atsam4s-xpro`](../../tree/atsam4s-xpro) | SAM4S Xplained Pro (ATSAM4SD32C) | PIO, SysTick, UART with interrupts and circular buffers, flash, I2C (TinyRTC), ADC, timer/counter compare, each with a small test program |
| [`atsam4s-mp-v1`](../../tree/atsam4s-mp-v1) | sensor-mp-v1 (ATSAM4S16C) | The same drivers plus board support for the [sensor-iot](https://github.com/jmgomez-IAA/sensor-iot) controller: flow meter, relay, address switch, LEDs, and a scheduler test |
| [`gr712rc`](../../tree/gr712rc) | GR712RC commercial board (dual-core LEON3FT) | SpaceWire drivers (several links, DMA descriptors, time codes), UART, general-purpose timers, interrupts, GPIO |
| `development` | — | Same as `master` |

## Layout

| Folder | Layer |
|---|---|
| `src/sys/start/<mcu>` | Start-up code (`crt0`, RAM initialisation, static constructors) and linker scripts |
| `src/mcal/<mcu>` | Microcontroller abstraction layer: register map and one driver per peripheral |
| `src/hal/<board>` | Board support: LEDs, switches and the devices wired on each board |
| `src/util` | Kormanyos' utilities: a subset of the C++ standard library for bare metal, memory and safety helpers |
| `src/app` | Test programs, one per peripheral |

Registers are accessed through the `mcal::reg::reg_access` templates, so most driver code resolves at
compile time and stays small.

## Building

Each branch has a `Makefile` that selects the board (`PLATFORM`) and the microcontroller (`MCAL`).
The toolchain paths point to where they were installed in 2018; edit `TOOL_PATH` to match yours.

- SAM4S branches: GNU Arm Embedded `arm-none-eabi-g++` (7-2018-q2), flashed with `edbg`.
- GR712RC branch: Gaisler BCC 2 (`sparc-gaisler-elf-g++`, `-mcpu=leon3 -mfix-gr712rc`), loaded with GRMON.

## Licence

- My own code: MIT, see [`LICENSE`](LICENSE).
- Files from Kormanyos' real-time-cpp (most of `src/util`, the register access templates and the start-up
  code) keep his copyright notice and the Boost Software License 1.0, see
  [`LICENSE_1_0.txt`](LICENSE_1_0.txt).
- In the `gr712rc` branch, `src/app/spw_periph_test.cpp` and `src/mcal/gr712rc/mcal_reg.h` were written
  for the PLATO project at IAA-CSIC and say so in their headers.

Datasheets and manuals are not included; links to them are in each branch's `resources/REFERENCES.md`
where they apply.
