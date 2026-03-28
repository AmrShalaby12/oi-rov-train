# Hardware Level 4 - Hero Field Operations

## Goal

Prepare hardware students to support the ROV during high-pressure pool runs and competition operations.

## Entry Standard

- can integrate and protect hardware subsystems
- understands test plans and failure logging

## Exit Standard

The student can validate readiness, isolate faults quickly, maintain documentation, and keep the electrical system competition-ready.

## Session 1 - Competition-Ready Power Validation

Focus:
Prove that the robot can power up and operate safely under mission conditions.

Tasks:

- run a final power budget review using measured loads where possible
- simulate a brownout or overload scenario and observe protections
- verify kill switch and emergency shutdown behavior

Check Questions:

- What is a brownout?
- Why should critical loads be separated from noisy or high-current loads?
- What evidence proves a power system is ready?

Model Answers:

- A brownout is a drop in voltage that causes unstable or failed operation.
- Critical loads should be separated so one disturbance does not collapse the whole system.
- Measured current, stable operation, protection behavior, and documented tests prove readiness.

Common Student Mistakes:

- trusting estimates after hardware changed
- validating only at idle, not under realistic load
- assuming emergency shutdown will work without rehearsal

## Session 2 - Fast Fault Isolation in the Pit

Focus:
Repair the right thing quickly and safely.

Tasks:

- run a timed 10-minute troubleshooting drill
- choose whether to repair, swap, or bypass a failed module
- restore labels and documentation after the intervention

Check Questions:

- What should be checked first in most electrical failures?
- When is replacement better than repair?
- Why should repaired systems be retested before release?

Model Answers:

- Power, ground, connectors, and obvious damage should be checked first.
- Replacement is better than repair when time is short and a trusted spare is available.
- Retesting is necessary because the intervention may solve one problem while creating another.

Common Student Mistakes:

- diving into deep theory before checking basics
- fixing a fault but leaving documentation outdated
- skipping the final retest because the clock is running

## Session 3 - Handover, Maintenance, and Sustainability

Focus:
Make the hardware knowledge survive beyond one event or one student.

Tasks:

- create a final wiring map and maintenance card
- define battery handling and charging routine
- hand over one subsystem to a newer student with a live explanation

Check Questions:

- Why is handover part of engineering, not admin work?
- What battery rules must never depend on memory alone?
- Why should maintenance be scheduled instead of reactive only?

Model Answers:

- Handover is part of engineering because undocumented systems are not truly maintainable.
- Charging state, storage rules, inspection steps, and safety limits must be written clearly.
- Scheduled maintenance catches degradation before it becomes a mission failure.

Common Student Mistakes:

- storing key knowledge in one lead only
- writing maintenance notes too late
- treating batteries like generic consumables

## Repeat Sessions

Repeat Session 1 if measured power data is still missing.
Repeat Session 2 if pit repairs remain slow or chaotic.
Repeat Session 3 if documentation and handover quality are weak.

## Exit Gate

Students pass this level when they can support one full mission rehearsal with:

- verified power readiness
- one controlled hardware failure drill
- one successful repair or module swap
- updated documents at the end of the run
