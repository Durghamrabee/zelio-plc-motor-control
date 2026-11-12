# Advanced Motor Start/Stop Control — Zelio Logic PLC

**Project 01 · Schneider Electric Zelio Logic · Ladder Diagram (LD)**  
**Author:** Durgham Rabee — Electronics & Communications Engineering  
**Version:** 1.0 · **Report date:** 11 November 2026  
**Target module:** `SR3B261BD`

An educational motor-control PLC project with **manual/automatic operation**, timed startup, warning indication, overload and contactor-feedback fault monitoring, alarm acknowledgement, and maintenance reminders.

> **Upload status:** Documentation is available in this repository. The author's original `Project_01_Start_Stop.zm2` and six-page `Project_01_Start_Stop.pdf`, along with ladder preview images, are part of the prepared release package but are **not yet committed to GitHub**. The complete package is available in the original ChatGPT conversation. Simulation success is stated in the PDF; it was not independently verified for this GitHub release.

## Engineering summary

| Parameter | Value |
| --- | --- |
| PLC | Schneider Electric Zelio Logic `SR3B261BD` |
| Used inputs | 11 — `I1`–`I9`, `IA`, `IB` |
| Used outputs | 10 — `Q1`–`Q9`, `QA` |
| `T1` startup delay | 5 seconds |
| `T2` warning flasher | Symmetrical, 1-second setting |
| `T3` running-time accumulator | 1 hour |
| `T4` contactor feedback delay | 2 seconds |
| `C1` maintenance counter | 10 motor starts |
| Ladder networks | 001–039 in the PDF export; network 011 is blank |

## Functions

- Manual/automatic operating mode and transition interlocks
- Start request and self-holding logic
- Delayed startup with flashing warning lamp
- Stop, overload and emergency-stop-status permissives
- Fault memory, manual reset, and common fault warning
- Contactor auxiliary-feedback monitoring
- Buzzer with separate alarm acknowledgement
- Running, stopped, manual, automatic and maintenance lamps

## Documents

- [Arabic overview](docs/README_AR.md)
- [PLC I/O mapping](docs/IO_MAPPING.md)
- [Ladder logic explanation](docs/CONTROL_LOGIC.md)
- [Simulation test plan](docs/TEST_PLAN.md)
- [Release notes and source files](docs/RELEASE_NOTES.md)

## Opening the native project

Once `source/Project_01_Start_Stop.zm2` is uploaded, open it in a compatible Schneider Electric Zelio Soft 2 installation and verify the selected `SR3B261BD` module, I/O configuration, timers, and safety logic. Do not infer native project compatibility from the PDF alone.

## Safety disclaimer

**Educational control logic, not a certified safety system.** The exported report marks the PLC watchdog inactive. The `ESTOP_OK` logic input cannot substitute for independently wired, appropriately rated emergency stop and overload protection. Do not connect actual machinery without a verified electrical design, safe isolation and commissioning tests.

## License

No open-source license is granted in this repository. © Durgham Rabee.  
[GitHub profile](https://github.com/Durghamrabee)
