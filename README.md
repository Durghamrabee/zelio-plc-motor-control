# Motor start and fault monitoring

**Schneider Electric Zelio Logic SR3B261BD** · Ladder Diagram · Project 01 · v1.0 · 11 November 2026

A run command tells the contactor to close. The auxiliary contact tells the controller whether it did. This project uses those two signals to detect a missing response, remember the fault and distinguish silencing the buzzer from resetting the fault.

[Zelio Soft 2 project](source/Project_01_Start_Stop.zm2) · [Six-page report](docs/Project_01_Start_Stop.pdf) · [Ladder diagrams](#ladder-logic-preview) · [العربية](docs/README_AR.md)

## Operating sequence

| Step | What the program checks | Expected response |
| --- | --- | --- |
| Select | Mode selector `I8` and a request from `I1` or `I9` | Accept the appropriate manual or automatic request when the permissives are valid. |
| Warn | Start delay `T1` and flasher `T2` | Flash `Q5` during the five-second delay. |
| Run | Run command `Q1` and feedback `IB` | Monitor the auxiliary contact after issuing the command. |
| Detect | No feedback within the two-second `T4` interval | Latch the feedback fault and inhibit the run output. |
| Acknowledge | Alarm acknowledge `I7` and manual reset `I4` | Acknowledge the buzzer separately from clearing the fault. |

The [I/O map](docs/IO_MAPPING.md) lists the report tags. The [control logic guide](docs/CONTROL_LOGIC.md) maps each function to its ladder networks.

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
| Ladder networks | 001–039 in the PDF export. Network 011 is blank |

## Ladder logic preview

### 1. Start permission, warning and maintenance

![Zelio ladder networks 001–020 showing the start request, run command, fault memory and service timers](docs/images/ladder-page-2.png)

Follow the start request through `T1` to the run coil on network 005. Networks 008–010 handle overload memory and the fault lamp. Networks 014–019 use two maintenance measures. The start counter triggers `Q6` after ten starts, while accumulated running time triggers `Q7` after one hour.

### 2. Mode changes and missing feedback

![Second ladder page showing the buzzer, mode selection, start memory and feedback monitor](docs/images/ladder-page-3.png)

Networks 023–033 separate the two operating modes and track transitions. Network 034 reads emergency-stop status. Networks 035–039 monitor the contactor and feed the common fault indication. Trace the acknowledgement path back to networks 020–022 to see why silencing the alarm leaves the fault memory intact.

## Simulation checks

Open the [.zm2 project](source/Project_01_Start_Stop.zm2) in Zelio Soft 2 and select simulation mode. Compare two runs with the same valid start request. In the first, supply the expected feedback before `T4` expires. In the second, leave feedback absent and observe the fault indication. Check the stop, acknowledgement and reset paths separately.

The original report records a successful simulation. The [12-case test plan](docs/TEST_PLAN.md) lists expected outcomes for further checks, including mode changes and power recovery. Individual results for those cases are not included.

[Release notes](docs/RELEASE_NOTES.md) · [File checksums](SHA256SUMS.txt) · [Change history](CHANGELOG.md)

## Safety disclaimer

**Educational control logic, not a certified safety system.** The exported report marks the PLC watchdog inactive. The `ESTOP_OK` logic input cannot substitute for independently wired, appropriately rated emergency stop and overload protection. Do not connect actual machinery without a verified electrical design, safe isolation and commissioning tests.

## License

No open-source license is granted in this repository. © Durgham Rabee.  
[GitHub profile](https://github.com/Durghamrabee)
