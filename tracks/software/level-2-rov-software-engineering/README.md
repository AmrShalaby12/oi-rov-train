# Software Level 2 - ROV Software Engineering

## Goal

Move students from coding exercises to real subsystem software used in an ROV.

## Entry Standard

- can solve beginner and lower-intermediate coding problems
- can write functions and basic tests

## Exit Standard

The student can read sensor data, structure code into modules, implement simple control logic, and support team integration.

## Session 1 - Sensor Data, Parsing, and Logging

Focus:
Read incoming data safely and turn it into usable information.

Tasks:

- read mock serial packets from a file or terminal stream
- validate packet fields and reject malformed packets
- log depth, temperature, and leak data into CSV with timestamps

Check Questions:

- Why should parsing and display logic be separated?
- Why are timestamps important in logs?
- What should happen when a packet is incomplete?

Model Answers:

- Parsing and display logic should be separated so the data layer stays testable and reusable.
- Timestamps are important because they let the team connect events to system behavior.
- Incomplete packets should be rejected or flagged instead of silently accepted.

Common Student Mistakes:

- trusting raw input without validation
- printing data without storing it
- mixing UI, parsing, and control logic in one file

## Session 2 - Control Loops and Safe Behavior

Focus:
Build software that changes robot behavior in a predictable and safe way.

Tasks:

- implement a deadband for joystick input
- write pseudocode for depth-hold using a target depth and current depth
- tune a simple P-only controller in simulation or spreadsheet form

Check Questions:

- Why is a deadband useful?
- What does the proportional term do in a controller?
- Why should actuator output be clamped?

Model Answers:

- A deadband prevents tiny input noise from moving the robot unnecessarily.
- The proportional term increases correction as the error increases.
- Output should be clamped so the controller stays within safe physical limits.

Common Student Mistakes:

- changing several tuning variables at once
- forgetting sign direction in control math
- treating noisy sensor data as perfect truth

## Session 3 - Modules, Tests, and Team Workflow

Focus:
Turn scripts into maintainable engineering code.

Tasks:

- split one program into `io`, `control`, and `utils` modules
- write unit tests for parsing and limit functions
- create one issue, one branch, one commit, and one merge-ready change summary

Check Questions:

- What is the benefit of modular code?
- What is the difference between unit tests and integration tests?
- Why should code reviews focus on behavior, not only style?

Model Answers:

- Modular code isolates responsibilities and reduces accidental breakage.
- Unit tests verify small pieces in isolation, while integration tests verify that parts work together.
- Reviews should focus on behavior because correct formatting cannot save broken logic.

Common Student Mistakes:

- creating modules with unclear ownership
- writing tests after breaking changes instead of before or during development
- reviewing code by opinion instead of expected behavior

## Repeat Sessions

Repeat Session 1 if students still trust unvalidated input.
Repeat Session 2 if students cannot explain control direction or safe limits.
Repeat Session 3 if module boundaries or test quality remain weak.

## Exit Gate

Students pass this level when they can build a small ROV subsystem demo that:

- reads at least one data stream
- applies a control or safety rule
- logs its behavior
- is split into modules
- includes at least 3 passing unit tests
