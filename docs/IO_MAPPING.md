# Physical Input/Output Mapping

Source: Project_01_Start_Stop.pdf, page 4. These are the original report tags, not verified external terminal wiring.

## Inputs

| PLC | Label | Function |
| --- | --- | --- |
| I1 | START_PB | Manual start pushbutton |
| I2 | STOP_PB | Stop command / permissive |
| I3 | OVERLOAD_OK | Overload protection healthy |
| I4 | RESET_PB | Manual fault reset |
| I5 | COUNTER_RESET | Start counter reset |
| I6 | RUNTIME_RESET | Running-time reset |
| I7 | ALARM_ACK | Audible alarm acknowledge |
| I8 | MODE_SELECTOR | Manual/automatic selection |
| I9 | AUTO_START | Automatic start request |
| IA | ESTOP_OK | E-stop status indication |
| IB | KM1_FEEDBACK | Motor contactor feedback |

## Outputs

| PLC | Label | Function |
| --- | --- | --- |
| Q1 | MOTOR_RUN | Contactor run command |
| Q2 | RUN_LAMP | Running indication |
| Q3 | STOP_LAMP | Stopped indication |
| Q4 | FAULT_LAMP | Fault indication |
| Q5 | WARNING_LAMP | Pre-start warning |
| Q6 | SERVICE_LAMP | Maintenance due after 10 starts |
| Q7 | RUNTIME_LAMP | Runtime maintenance warning |
| Q8 | FAULT_BUZZER | Audible warning |
| Q9 | MANUAL_LAMP | Manual mode indicator |
| QA | AUTO_LAMP | Automatic mode indicator |

## Timing and counting

| ID | Report name | Type | Preset |
| --- | --- | --- | --- |
| T1 | START_DELAY | On-delay, Function A | 005.0 s |
| T2 | WARNING_FLASH | Symmetrical flashing, Function D | 001.0 s |
| T3 | MOTOR_RUNTIME | Accumulated runtime, Function T | 01:00 H.Mn |
| T4 | FEEDBACK_DELAY | On-delay, Function A | 002.0 s |
| C1 | Motor start counter | Latching counter | 10 pulses |

Auxiliary relays `M1`–`M9` and `MA`–`ME` hold fault, permission, operating mode, start, and acknowledgement state.

**Note:** Input contact polarity and the actual electrical wiring must be validated independently. `ESTOP_OK` is a status signal, not proof of a safety-rated E-stop circuit.

## Report reference

See [the original PDF (page 4)](Project_01_Start_Stop.pdf) for the physical input/output tables and PLC function settings.
