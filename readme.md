<h1 align="center">EPOS2 CANopen Controller</h1>

<p align="center">
  A CANopen master on a single <b>STM32F103</b> that drives up to <b>four maxon EPOS2 servo drives in sync</b>,
  streaming PDO position set-points over a 1 Mbit/s CAN bus for exoskeleton gait trajectories.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-STM32F103-03234B?logo=stmicroelectronics" alt="STM32F103">
  <img src="https://img.shields.io/badge/RTOS-uC%2FOS--II-6a3d9a" alt="uC/OS-II">
  <img src="https://img.shields.io/badge/stack-CanFestival%20(CANopen)-orange" alt="CanFestival">
  <img src="https://img.shields.io/badge/drive-maxon%20EPOS2-2e7d32" alt="maxon EPOS2">
  <img src="https://img.shields.io/badge/language-C-555555?logo=c" alt="C">
</p>

<p align="center">
  <img src="docs/canopen-controller.jpg" width="300" alt="STM32 CANopen controller board (illustration)">
</p>

<!-- TODO: replace the illustration with a photo of the real board wired to the EPOS2 drives, or a short GIF of the exoskeleton joints moving. -->

## Why this project

A rehabilitation exoskeleton moves a patient's legs through repeated gait cycles to help rebuild the link between
muscles and nerves, so the joint positions must be precise. Position control is the simplest way to follow such a
trajectory: send a series of position points and the motor follows them, and the trajectory can be changed in real time.

Our earlier set-up had two problems:

- **Jitter.** The PC sent a new point every 100 ms, but in position mode the EPOS2 plans its own move between points
  (accelerate, cruise, decelerate to zero) without knowing the interval. The motor often reached a point early, stopped
  and waited for the next one. These stops made speed and acceleration discontinuous and caused strong jitter: the
  trajectory and the timing were not aligned.
- **No real-time guarantee.** The PC ran LabVIEW on Windows, which is not a real-time OS, so other programs could
  disturb the control loop.

This project moves the control loop to a real-time STM32 CANopen master. A SYNC message every cycle and PDO set-points
keep all drives on the same clock, so each point arrives exactly on time.

## Highlights

- **Multi-axis synchronous control** — one STM32F103 acts as CANopen master for 4 EPOS2 nodes (IDs 2–5), using SYNC + PDO to update all joints in the same cycle. Measured stable periods: **5 ms** for one motor, **10 ms** for two, **15 ms** for four.
- **Real-time firmware architecture** — uC/OS-II tasks for CAN receive, CAN transmit, drive management and the remote control; 100-message CAN RX/TX queues so no frame is lost when traffic bursts.
- **Full drive bring-up over SDO** — object dictionary built from the EPOS2 firmware specification; fault reset, following-error window, velocity/acceleration limits, operating mode, NMT state changes and homing to a stored zero, all from the MCU.
- **Gait playback** — 450-sample hip and knee flexion profiles played on both legs, the contralateral side offset by half a gait cycle, at 15 ms per sample (≈ 6.75 s per stride).
- **Operator-friendly** — an infrared remote (USART2) starts PDO mode and picks how many strides to run (1, 2, or long sessions of `60*60/7` / `120*60/7` strides); the run stops itself and returns every joint home.
- **Debuggable by design** — per-module debug macros (`CAN_SEND_MSG`, `TPDO_MSG`, `SYNC_MSG`, `ROW_MSG`, `ERROR`, …) switch serial logging on only where needed; `ROW_MSG` prints set-point vs. actual position for offline plotting.
- **Two implementations** — `PDO/` (CANopen stack, multi-axis) and `SDO/` (a hand-written, library-free SDO driver for velocity and position control), showing the path from first principles to a full protocol stack.

## System overview

<p align="center">
  <img src="docs/system-overview.png" width="620" alt="System overview: IR remote and serial log on the STM32; uC/OS-II tasks; SYNC/TPDO timer; CAN bus at 1 Mbit/s to EPOS2 nodes 2-5 and maxon motors">
</p>

1. **Bring-up** (`Epos_Task` → `EposMaster_Start`, `EPOS/conf_epos.c`): map RPDO/TPDO COB-IDs for nodes 2–5, reset and configure each drive by SDO, set *Position Mode*, enable operation, then wait for a remote-control command.
2. **Homing**: each joint is moved to its stored zero (`home[]`) before streaming starts.
3. **Streaming**: the CANopen timer (TIM2) emits SYNC every period (object `0x1006`). After each SYNC, `_post_TPDO()` (`EPOS/canopen-interface.c`) writes the next trajectory sample for every joint into the master's object dictionary, and the PDOs carry them to the drives. Actual positions come back by PDO.
4. **Transmit pacing**: `CANSend_Task` takes frames from the TX queue, retries if all mailboxes are full, and waits 2 ms between frames. This gave stable dual-drive operation at 10 ms.
5. **Stop**: after the requested number of strides the timer stops, the network returns to *Pre-operational*, speed limits are lowered and all joints return home.

## Hardware

| Component | Detail |
|---|---|
| Controller | STM32F103 (72 MHz). Keil target STM32F103RC for `PDO/`, STM32F103ZE for `SDO/` |
| Drives | maxon EPOS2 (`SDO/` targets the EPOS2 50/5), CAN node IDs 2–5 |
| CAN bus | CAN1, 1 Mbit/s (36 MHz APB1, prescaler 3, 12 tq). PB8/PB9 or PA11/PA12 |
| Remote control | IR receiver module on USART2, 9600 baud |
| Debug | USART1, 115200 baud. J-Link / ITM |

## Repository structure

```text
PDO/                        CANopen master (main project)
├── Core/
│   ├── APP/app.c           uC/OS-II tasks: CAN RX/TX, EPOS management, IR remote
│   ├── BSP/                clock, CAN, UART, timer, GPIO configuration
│   ├── Func/               CAN <-> CANopen glue, RX/TX queues, debug macros
│   └── Src/main.c          board init, OS start
├── EPOS/
│   ├── conf_epos.c/.h      EPOS2 object dictionary, SDO configuration, PDO mapping, start/stop
│   ├── canopen-interface.c CANopen callbacks; per-SYNC trajectory update (_post_TPDO)
│   ├── HW_epos.c           multi-node reset / enable / homing
│   ├── sdo_control.c       blocking SDO read/write
│   ├── nmt_control.c       NMT commands
│   └── gait.c/.h           hip / knee gait trajectories
├── Middlewares/
│   ├── CANOpen/            CanFestival stack + master dictionary (Cfg/dict.c)
│   └── uCOS-II/            RTOS kernel and Cortex-M3 port
├── Keil/Epos2_controller.uvprojx
├── cc_1.ioc                STM32CubeMX configuration
└── img/                    test plots
SDO/Epos2-50-5/             hand-written SDO driver (STM32 standard peripheral library)
└── USER/                   epos.c, can.c, timer, USART; Keil project STM32-DEMO.uvprojx
```

## Branches

- `master` (recommended): full project, `PDO/` and `SDO/`.
- `shanghai_demo`: standalone copy of the PDO demo.
- `exo`: four-joint exoskeleton version with a gait trajectory queue.
- `soft_knee_exo`: two-drive compliant-knee project.
- `CMP_period`: benchmark of SYNC periods (5, 10, 15 ms).

## Build & run

1. Open `PDO/Keil/Epos2_controller.uvprojx` in Keil MDK-ARM (or regenerate peripherals from `PDO/cc_1.ioc` with STM32CubeMX).
2. Set the number of drives in `PDO/EPOS/HW_epos.c` (`NumControllers`) and the SYNC period in `PDO/EPOS/conf_epos.c` (`TestMaster_obj1006 = MS5 / MS10 / MS15`). The RPDO/TPDO COB-IDs for nodes 2–5 are set in `SetMyDict()`.
3. Choose the trajectory in `PDO/EPOS/canopen-interface.c` (`ARRAY_H`, `ARRAY_K`; `_post_TPDO()` calls `assive`, `sin_cos_test` or `Test_curve`). Set joint zero positions in `home[]` in `conf_epos.c`.
4. Build, flash over J-Link / SWD, and open a serial terminal on USART1 (115200 baud).
5. Power the EPOS2 drives. The firmware configures them and waits. Press a key on the IR remote to home the joints and start PDO streaming.
6. To plot tracking, enable `ROW_MSG` in `PDO/Core/Func/debug.h`. It prints set-point and actual position for every joint each cycle.

<!-- TODO: add the IR remote key mapping (codes 0x0C, 0x18, 0x19, 0x0D) to physical buttons. -->

## Results

Four EPOS2 drives tracking the same set-point. Logs streamed over serial and plotted.

<p align="center">
  <img src="docs/sine-4motors-10ms.jpg" width="640" alt="Four motors tracking a sine trajectory at a 10 ms control period">
  <br><em>Sine trajectory, 4 drives, 10 ms control period</em>
</p>

<p align="center">
  <img src="docs/square-4motors-15ms.png" width="640" alt="Four motors tracking a square-wave trajectory at a 15 ms control period">
  <br><em>Square-wave step response, 4 drives, 15 ms control period</em>
</p>

<!-- TODO: label axes (sample index vs. encoder counts) and the trace colours (set-point vs. each node). -->

## Performance & known limitations

| Measured limit | Cause | Direction for improvement |
|---|---|---|
| Minimum stable period: 10 ms with 2 drives, 15 ms with 4 (5 ms with 1) | Frames must be spaced out (2 ms between frames in `CANSend_Task`) for the drives to stay synchronised. It is not yet confirmed that a delay is the only fix | Pack several joints into one PDO, use hardware TX mailbox priorities or interrupt-driven sending instead of a fixed task delay, and measure bus load |
| Tens of milliseconds from command to motor motion | SYNC-based position updates plus the drive's own trajectory handling | Use the drive's interpolated-position (PVT) mode (already set up in `Node_setMode`) or move to EPOS4 cyclic synchronous modes |

## Related

- **[Epos4_CanOpen_Controller](https://github.com/linghuix/Epos4_CanOpen_Controller)**: the same STM32 CANopen approach for maxon EPOS4 drives.

## Author

**Linghui Xu**, PhD candidate, KTH MoveAbility Lab, KTH Royal Institute of Technology.
Research: exoskeletons, rehabilitation, gait analysis, wearable sensors.
Website: [linghuix.github.io](https://linghuix.github.io)

Developed at Zhejiang University (supervisor: Prof. Canjun Yang).

CANopen stack: CanFestival. RTOS: Micrium uC/OS-II.
