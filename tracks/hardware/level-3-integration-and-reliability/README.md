# Hardware Level 3 - Integration and Reliability

## Goal

Teach students to build electronics that survive full-system integration, water exposure risk, and repeated field use.

## Entry Standard

- can work with sensors, microcontrollers, and actuator interfaces

## Exit Standard

The student can identify noise sources, plan protected packaging, run acceptance tests, and document failure analysis.

## Session 1 - Grounding, Noise, and EMI

Focus:
Recognize why systems fail only after everything is connected.

Tasks:

- map all grounds in a sample ROV wiring layout
- identify likely noise sources near motors and switching regulators
- propose one filtering or wiring improvement for each issue

Check Questions:

- What is a ground loop?
- What does a decoupling capacitor help with?
- Why should routing matter as much as component choice?

Model Answers:

- A ground loop is an unwanted multiple-return path that can create noise or measurement error.
- A decoupling capacitor helps smooth local voltage disturbances near components.
- Routing matters because poor paths can inject noise even when the parts themselves are good.

Common Student Mistakes:

- treating ground as one invisible magic node
- placing sensitive signal wires next to noisy power paths
- adding filters without understanding the failure source

## Session 2 - Waterproof Packaging and Electrical Protection

Focus:
Reduce water-entry risk and make failures easier to detect.

Tasks:

- design an enclosure layout with glands, strain relief, and service access
- inspect an O-ring or seal interface from the electronics point of view
- create a leak test checklist for an electronics housing

Check Questions:

- Why is access planning important in an enclosure?
- What is the difference between waterproofing and pressure tolerance?
- Why should leak tests be procedural instead of casual?

Model Answers:

- Access planning is important because a perfect layout on paper fails if connectors and components cannot be serviced.
- Waterproofing means resisting water entry, while pressure tolerance concerns survival under depth pressure.
- Leak tests should be procedural so results are repeatable and not based on assumptions.

Common Student Mistakes:

- overpacking enclosures with no service space
- assuming one successful test means permanent safety
- routing wires so they load the seal directly

## Session 3 - Test Plans, Failure Logs, and Spares

Focus:
Treat reliability as a process, not a personality trait.

Tasks:

- write an acceptance test plan for a power and sensor module
- log one failure with symptom, cause, fix, and prevention
- assemble a spare kit list with reason for each part

Check Questions:

- What makes an acceptance test meaningful?
- Why should failure logs include prevention, not only repair?
- Why is a spare kit part of engineering quality?

Model Answers:

- An acceptance test is meaningful when it has clear pass and fail criteria tied to real use.
- Failure logs should include prevention so the team learns and stops repeating the same issue.
- A spare kit is part of engineering quality because the field environment rewards prepared teams.

Common Student Mistakes:

- writing tests that say "works fine" with no numbers
- replacing parts without understanding the failure
- carrying random spare parts instead of critical ones

## Repeat Sessions

Repeat Session 1 if integration still causes unexplained sensor or comms issues.
Repeat Session 2 if enclosure layouts remain hard to service or risky.
Repeat Session 3 if failures are fixed but not learned from.

## Exit Gate

Students pass this level when they can present:

- one cleaned-up integrated wiring map
- one enclosure and protection plan
- one acceptance test sheet
- one completed failure log with preventive action
