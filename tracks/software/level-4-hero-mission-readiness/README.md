# Software Level 4 - Hero Mission Readiness

## Goal

Prepare software students to operate under full mission pressure with reliable control, telemetry, logging, and failure handling.

## Entry Standard

- can build modular subsystem code
- can log and test software behavior
- understands simple vision or AI support methods

## Exit Standard

The student can support a real mission run, explain software architecture, and recover from common field failures.

## Session 1 - Mission State Machines and Failsafes

Focus:
Turn separate software features into one predictable mission flow.

Tasks:

- design a mission state machine for startup, arm, execute, fault, and recover states
- add a watchdog or timeout rule for lost telemetry
- define operator override behavior for unsafe automatic actions

Check Questions:

- Why is a state machine better than many hidden flags?
- What is a fail-safe?
- Why should manual override remain available?

Model Answers:

- A state machine makes allowed transitions explicit and easier to test.
- A fail-safe moves the system into a safer condition when expected information or control is lost.
- Manual override should remain available because real environments create failures no model predicts perfectly.

Common Student Mistakes:

- adding states with no clear entry and exit conditions
- forgetting startup and shutdown behavior
- relying on one sensor without timeout handling

## Session 2 - Telemetry, UI, and Post-Run Analysis

Focus:
Give operators useful information without creating overload.

Tasks:

- define the minimum live telemetry needed for a pilot
- build a simple dashboard or text console with alerts
- replay one mission log and identify at least two improvement actions

Check Questions:

- Why can too much telemetry reduce performance?
- What information should always be timestamped?
- What makes an alert useful instead of distracting?

Model Answers:

- Too much telemetry reduces performance because operators cannot separate signal from noise under stress.
- Sensor values, commands, state changes, and major faults should always be timestamped.
- A useful alert is relevant, timely, and tied to a clear action.

Common Student Mistakes:

- filling screens with low-value data
- using colors or sounds with no priority logic
- reviewing runs by memory instead of logs

## Session 3 - Code Freeze, Bug Bash, and Competition Support

Focus:
Stabilize the software before competition instead of chasing endless new features.

Tasks:

- define a code freeze date and an exception rule
- run a bug bash with seeded failures
- prepare a field support checklist for startup, reset, and log collection

Check Questions:

- Why is code freeze necessary?
- What is the difference between a blocker and a nice-to-have?
- Why should the team prepare operational scripts and checklists?

Model Answers:

- Code freeze is necessary so reliability can improve before high-pressure events.
- A blocker prevents safe or successful mission operation, while a nice-to-have only improves convenience.
- Operational scripts and checklists reduce mistakes when stress is high and time is short.

Common Student Mistakes:

- adding last-minute features
- fixing symptoms without reproducing the cause
- storing important knowledge only in one student

## Repeat Sessions

Repeat Session 1 if software behavior is still unpredictable during integration.
Repeat Session 2 if operators miss critical information or logs are incomplete.
Repeat Session 3 if the team keeps changing code late without verification.

## Exit Gate

Students pass this level when they can support one full mission simulation that includes:

- startup checks
- mission execution
- one controlled injected failure
- full log capture
- one calm post-run software review with action items
