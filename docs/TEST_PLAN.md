# Recommended Simulation and Safety Test Plan

**Status:** Test cases proposed for the GitHub release, **not independent results**. The original PDF states "Simulation tested successfully", but includes no comprehensive test log.

## Test cases

| ID | Test case | Expected result to verify |
| --- | --- | --- |
| T01 | Manual start when permissives are valid | After ~5 s, `Q1` energizes |
| T02 | Stop button while motor is running | `Q1` de-energizes |
| T03 | Remove overload healthy indication | `Q1` drops; overload fault recorded |
| T04 | Activate emergency-stop indication | Motor output inhibited |
| T05 | Change Manual/Auto mode while start is active | No unintended restart |
| T06 | Contactor feedback not received | Fault after ~2 s of `T4` |
| T07 | Acknowledge alarm buzzer | Buzzer silences without clearing fault |
| T08 | Reset fault while unsafe input is present | Motor remains inhibited |
| T09 | Generate 10 distinct starts | `Q6` maintenance indication |
| T10 | Accumulate 1 hour of run time | `Q7` runtime indication |
| T11 | Reset start count and runtime while stopped | Reset accepted under expected conditions |
| T12 | Power recovery / mode transitions | No automatic unsafe restart |

## Required test evidence

- Controller/module configuration and Zelio Soft version
- Input states and output transitions, preferably recorded via simulation screenshots
- Results for normal, negative, and boundary cases
- Verification of physical E-stop, overload and contactor hardware before commissioning

## Safety

The program contains an `ESTOP_OK` input and overload monitoring, but these cannot replace an independently designed emergency-stop and motor-protection system. The export indicates the PLC watchdog is inactive. Any field implementation requires proper isolation, external protective devices, validated wiring and qualified review.
