# Hardware Level 0 - Electrical Basics and Safety

## Goal

Take absolute beginners from tool fear to safe and correct handling of simple electrical work.

## Entry Standard

- no prior electronics knowledge required

## Exit Standard

The student can work safely, identify common components, use a multimeter for basic checks, and assemble a simple circuit.

## Session 1 - Electrical Safety and Tool Handling

Focus:
Build safe habits before touching powered systems.

Tasks:

- identify the function of a multimeter, soldering iron, wire stripper, and heat gun
- demonstrate correct PPE and workspace setup
- perform a power-off continuity test on a simple wire path

Check Questions:

- What is the difference between voltage and current?
- When should continuity be tested?
- Why should exposed joints be insulated?

Model Answers:

- Voltage is electrical potential difference, while current is the flow of charge.
- Continuity should be tested on an unpowered circuit.
- Exposed joints should be insulated to prevent shorts, corrosion, and accidental contact.

Common Student Mistakes:

- probing live circuits carelessly
- confusing measurement modes on the multimeter
- skipping insulation and strain relief

## Session 2 - Components, Polarity, and Breadboarding

Focus:
Understand what common parts do and how to connect them correctly.

Tasks:

- build an LED and resistor circuit on a breadboard
- identify resistor, switch, fuse, capacitor, and diode samples
- read a simple pinout from a datasheet

Check Questions:

- Why is a resistor needed with an LED?
- What happens if a polarized component is reversed?
- Why should students read pinouts instead of guessing from shape?

Model Answers:

- A resistor limits current so the LED operates safely.
- A reversed polarized component may fail, heat up, or simply not work.
- Pinouts must be read because similar-looking parts can have very different connections.

Common Student Mistakes:

- placing parts across the wrong breadboard rows
- assuming every connector orientation is obvious
- treating all components as non-polar

## Session 3 - Measurement and Basic Debugging

Focus:
Use measurements to explain failures instead of guessing.

Tasks:

- measure battery voltage and compare it to expected values
- trace an intentional open-circuit fault with a multimeter
- draw a simple schematic for the built practice circuit

Check Questions:

- What does a continuity beep mean?
- Why should expected values be written before measuring?
- What is the first question in debugging an electrical fault?

Model Answers:

- A continuity beep usually means there is a low-resistance path between the probes.
- Expected values should be written first so the measurement can be judged objectively.
- The first question is whether power, ground, and connection paths are actually correct.

Common Student Mistakes:

- measuring without a clear expected value
- jumping randomly between points
- failing to distinguish schematic logic from physical layout

## Repeat Sessions

Repeat Session 1 if tool safety is still weak.
Repeat Session 2 if students miswire basic components repeatedly.
Repeat Session 3 if they still debug by touching and guessing instead of measuring.

## Exit Gate

Students pass this level when they can safely build and explain a simple circuit that includes:

- one power source
- one load
- one protection or limiting element
- one correct measurement of voltage or continuity
