# Logic-Based Home Security System

A small Python project demonstrating propositional logic and **forward chaining** for a simulated smart-home security system.

## Requirements

- Python 3.9 or newer
- Visual Studio Code
- No third-party Python packages are required.

## Project files

```text
logic_home_security_system/
├── main.py
├── test_security.py
└── README.md
```

## Run in VS Code

1. Extract `logic_home_security_system.zip`.
2. Open VS Code.
3. Select **File → Open Folder** and choose the extracted `logic_home_security_system` folder.
4. Ensure Python is installed. In VS Code, install the Microsoft **Python** extension if needed.
5. Open **Terminal → New Terminal**.
6. Run:

   ```bash
   python main.py
   ```

   On some Windows installations, use:

   ```powershell
   py main.py
   ```

7. The program runs all four scenarios and prints each inference step and the final decision.

## Run one scenario

```bash
python main.py --scenario all_clear
python main.py --scenario intrusion
python main.py --scenario fire
python main.py --scenario false_positive
```

## Run tests

```bash
python -m unittest -v
```

## Knowledge base

The knowledge base contains these propositional symbols (among others):

- Sensor facts: `motion_detected`, `door_open`, `window_open`, `smoke_detected`
- System state: `system_armed`, `system_disarmed`, `night_mode`, `day_mode`
- Derived events/actions: `suspicious_activity`, `possible_intrusion`, `security_alert`, `fire_suspected`, `fire_alert`, `alarm_triggered`, `owner_notification`, `emergency_notification`, `routine_motion`

## Rules in plain English

| Rule | IF (all conditions are true) | THEN infer |
|---|---|---|
| R1 | motion detected AND night mode | suspicious activity |
| R2 | door open AND system armed | possible intrusion |
| R3 | window open AND system armed | possible intrusion |
| R4 | suspicious activity AND system armed | possible intrusion |
| R5 | possible intrusion | security alert |
| R6 | security alert | alarm triggered |
| R7 | smoke detected | fire suspected |
| R8 | fire suspected | fire alert |
| R9 | fire alert | alarm triggered |
| R10 | fire alert | emergency notification |
| R11 | security alert | owner notification |
| R12 | motion detected AND day mode AND system disarmed | routine motion |

In implication notation, for example:

`motion_detected ∧ night_mode → suspicious_activity`

`possible_intrusion → security_alert`

`security_alert → alarm_triggered`

## How forward chaining works

1. Start with the facts supplied by the selected scenario.
2. Check each rule. If every condition is already known, infer its conclusion.
3. Add each newly inferred fact to the knowledge base and record which rule produced it.
4. Repeat the rule checks until a full pass produces no new facts.
5. Decide whether `alarm_triggered` and notification facts are present.

This is a teaching simulation, not a real security product. Real installations need professionally designed sensors, fail-safe behavior, and tested emergency procedures.
