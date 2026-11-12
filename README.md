# Advanced Motor Start/Stop Control — Zelio Logic PLC

**Project 01 · Schneider Electric Zelio Logic · Ladder Diagram (LD)**  
**Author:** Durgham Rabee — Electronics & Communications Engineering  
**Version:** 1.0 · **Report date:** 11 November 2026  
**Target module:** `SR3B261BD`

An educational motor-control PLC project with **manual/automatic operation**, timed startup, warning indication, overload and contactor-feedback fault monitoring, alarm acknowledgement, and maintenance reminders.

> **Repository status:** The original Zelio `.zm2` program, six-page PDF report, and two ladder preview images are now committed. Their Git blob hashes were checked against the author's uploaded files. The report states the simulation was successful; no independent simulation or physical commissioning has been performed for this publication.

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

## Program and report

- **[Download original Zelio project (.zm2)](source/Project_01_Start_Stop.zm2)** — open with a compatible version of Zelio Soft 2.
- **[Read the full 6-page PDF report](docs/Project_01_Start_Stop.pdf)** — exported ladder diagrams, I/O lists, timers and counter settings.
- **[Ladder diagram, page 2](docs/images/ladder-page-2.png)** · **[Ladder diagram, page 3](docs/images/ladder-page-3.png)**
- [File integrity checksums](SHA256SUMS.txt)

### Ladder logic preview

![Zelio ladder diagram — report page 2](docs/images/ladder-page-2.png)

![Zelio ladder diagram — report page 3](docs/images/ladder-page-3.png)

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

Download the [native `.zm2` file](source/Project_01_Start_Stop.zm2) and open it in a compatible Schneider Electric Zelio Soft 2 installation. Verify the `SR3B261BD` module configuration, ladder operations, timing and I/O assignments before making hardware connections. The file has been published intact, but it was not independently run in Zelio Soft during this repository update.

## Safety disclaimer

**Educational control logic, not a certified safety system.** The exported report marks the PLC watchdog inactive. The `ESTOP_OK` logic input cannot substitute for independently wired, appropriately rated emergency stop and overload protection. Do not connect actual machinery without a verified electrical design, safe isolation and commissioning tests.

## License

No open-source license is granted in this repository. © Durgham Rabee.  
[GitHub profile](https://github.com/Durghamrabee)
