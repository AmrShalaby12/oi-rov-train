# Hardware Level 1 - Power and Circuit Building

## Goal

Move students from tiny practice circuits to practical ROV electrical building blocks.

## Entry Standard

- understands Level 0 safety and measurement basics

## Exit Standard

The student can estimate power demand, choose basic protection, wire cleanly, and produce simple power diagrams.

## Session 1 - Batteries, Power Budget, and Fuse Logic

Focus:
Understand how much power the system needs and how to protect it.

Tasks:

- estimate current draw for a small ROV subsystem list
- calculate power using voltage and current
- choose a fuse location near the source in a simple diagram

Check Questions:

- What is the formula for electrical power?
- Why should the fuse be close to the source?
- Why is design margin important?

Model Answers:

- Electrical power equals voltage multiplied by current.
- The fuse should be close to the source so the wire is protected as early as possible.
- Design margin is important because real loads and conditions vary from ideal estimates.

Common Student Mistakes:

- adding voltages instead of currents
- sizing wires and fuses with no margin
- ignoring startup surge current

## Session 2 - Regulation, Distribution, and Wiring Discipline

Focus:
Deliver the right voltage cleanly and safely to each load.

Tasks:

- compare a buck converter and a linear regulator by use case
- draw a power distribution plan with separate branches for logic and motors
- label every wire in a practice harness

Check Questions:

- Why should noisy motor loads be separated from logic loads?
- What causes voltage drop in wires?
- Why does wire labeling matter during field repair?

Model Answers:

- Noisy motor loads should be separated because they inject switching noise and transients into sensitive electronics.
- Voltage drop is caused by current flowing through wire resistance.
- Wire labeling matters because fast repair depends on clear identification under pressure.

Common Student Mistakes:

- mixing all loads on one unclear branch
- building neat-looking harnesses with no labels
- choosing connectors based only on availability

## Session 3 - Connectors, Soldering Quality, and Proto Boards

Focus:
Build connections that survive handling and testing.

Tasks:

- crimp or solder one connector pair correctly
- identify a good joint and a cold joint
- assemble a small proto board carrying a sensor or indicator circuit

Check Questions:

- What makes a solder joint unreliable?
- Why is strain relief necessary?
- When is a prototype board better than loose wires?

Model Answers:

- A solder joint is unreliable when it has poor wetting, movement during cooling, or weak mechanical support.
- Strain relief is necessary because wire movement should not load the electrical joint directly.
- A prototype board is better when the same circuit must remain stable over repeated handling.

Common Student Mistakes:

- overheating pads and insulation
- leaving wires unsupported near connectors
- accepting electrically working joints that are mechanically weak

## Repeat Sessions

Repeat Session 1 if power calculations are inconsistent.
Repeat Session 2 if wiring plans remain messy or unlabeled.
Repeat Session 3 if connection quality is not repeatable.

## Exit Gate

Students pass this level when they can produce:

- one power budget sheet
- one clean wiring diagram
- one fused and labeled practice harness
- one correctly assembled proto circuit
