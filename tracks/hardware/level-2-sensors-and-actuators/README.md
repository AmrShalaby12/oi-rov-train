# Hardware Level 2 - Sensors, Actuators, and Embedded Control

## Goal

Bring students into real ROV subsystem integration with microcontrollers, sensors, ESCs, and communication links.

## Entry Standard

- can build and measure simple circuits
- understands basic power distribution

## Exit Standard

The student can interface sensors, command actuators safely, and explain major electrical interfaces in the ROV.

## Session 1 - Microcontrollers and I/O

Focus:
Understand how embedded hardware reads signals and drives outputs.

Tasks:

- blink an LED from a microcontroller
- read one digital input and one analog input
- generate a PWM output and explain what it controls

Check Questions:

- What is the difference between analog and digital input?
- What does PWM represent?
- Why are pull-up or pull-down rules important?

Model Answers:

- Analog input measures a range of values, while digital input reads discrete states.
- PWM represents a pulsed signal whose duty cycle can control average output or command values.
- Pull-up or pull-down rules are important because floating inputs create unstable readings.

Common Student Mistakes:

- assuming every sensor output is the same type
- forgetting shared ground between controller and peripheral
- connecting signals without checking voltage compatibility

## Session 2 - ROV Sensors and Calibration

Focus:
Use sensors as measured instruments, not magical truth sources.

Tasks:

- calibrate a pressure or depth sensor using known points
- test a leak sensor and define a pass or fail threshold
- mount an IMU in a known orientation and document axes

Check Questions:

- Why is calibration needed?
- What is sensor drift?
- Why should axis orientation be documented?

Model Answers:

- Calibration is needed because raw sensor output rarely matches real units perfectly.
- Sensor drift is gradual change in output over time or temperature even without the intended change in input.
- Axis orientation should be documented so software and mechanics interpret the same direction system.

Common Student Mistakes:

- trusting factory defaults without validation
- mixing coordinate frames between teams
- testing sensors only once instead of repeatedly

## Session 3 - ESCs, Thrusters, and Tether Communication

Focus:
Handle the power and signal path of propulsion and communication safely.

Tasks:

- arm an ESC using a safe step-by-step checklist
- test a thruster command range at low power first
- send a basic serial message over a mock tether or long cable setup

Check Questions:

- Why should ESC testing start at low power?
- Why is twisted pair useful in communication links?
- Why must signal ground be considered in control links?

Model Answers:

- ESC testing should start at low power to reduce injury and damage risk while verifying direction and response.
- Twisted pair is useful because it reduces noise pickup and improves signal integrity.
- Signal ground must be considered because a signal reference is needed for reliable interpretation.

Common Student Mistakes:

- powering thrusters before confirming mounting safety
- assuming long cables behave like short bench wires
- ignoring communication noise during motor operation

## Repeat Sessions

Repeat Session 1 if students still confuse I/O types.
Repeat Session 2 if calibration results are not documented or repeatable.
Repeat Session 3 if actuator testing is rushed or unsafe.

## Exit Gate

Students pass this level when they can demonstrate a small subsystem that:

- reads one sensor
- calibrates or scales the value
- sends or displays the reading
- drives one controlled output safely
