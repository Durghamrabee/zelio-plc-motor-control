# PLC Ladder Control Logic

Based on the author's six-page exported report, with ladder diagrams on pages 2–3. This is a functional guide, not a verified reconstruction of every contact in the native project.

| Networks | Function |
| --- | --- |
| 001 | Motor run permission from Stop, Overload and latched faults |
| 002–003 | Start request generation and self-hold |
| 004 | `T1` five-second start delay |
| 005 | `Q1` motor run command under valid permissives |
| 006–007 | Running/stopped lamps |
| 008–009 | Overload fault memory and manual reset |
| 010 | Common fault lamp |
| 011 | Blank in the PDF export despite a start-release comment |
| 012–013 | Warning lamp flasher `T2`, `Q5` |
| 014–016 | Start counter, counter reset and service lamp |
| 017–019 | Runtime accumulation and maintenance lamp |
| 020–022 | Fault acknowledgement and buzzer |
| 023–024 | Manual and automatic mode logic |
| 025–026 | Mode-change interlocks |
| 027–028 | Manual/automatic start pulse logic |
| 029–031 | Start-release and previous-state memory |
| 032–033 | Mode indicator lamps |
| 034 | Emergency-stop status monitoring |
| 035–037 | `T4` contactor feedback monitor, fault latch and reset |
| 038–039 | Common fault detection |

Report slots 040–042 are blank.

## Conceptual sequence

```mermaid
flowchart TD
  A[Select manual or automatic mode] --> B[Receive start request]
  B --> C{Run permissives and mode valid?}
  C -->|No| X[Motor run inhibited]
  C -->|Yes| D[Hold start request]
  D --> E[T1 startup delay and T2 warning]
  E --> F{Delay complete and safety inputs valid?}
  F -->|No| X
  F -->|Yes| G[Q1 motor run command]
  G --> H[Monitor feedback, overload and maintenance]
  H -->|Fault| X
  H -->|Valid| G
```

This flow is explanatory only. The `.zm2` project needs to be opened in a compatible Zelio Soft release, simulated, and verified for transition edge cases and correct fault/reset behavior.

## Reference diagrams

- [Original six-page PDF report](Project_01_Start_Stop.pdf)
- [Ladder diagram, page 2](images/ladder-page-2.png)
- [Ladder diagram, page 3](images/ladder-page-3.png)

These images are taken from the author's PDF export; examine the native `.zm2` project in Zelio Soft 2 for editing and simulation.
