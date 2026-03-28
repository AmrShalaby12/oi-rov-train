# Software Level 1 - Problem Solving Foundations

## Goal

Build algorithmic thinking so students can solve structured problems before they jump into larger ROV software work.

## Entry Standard

- can write small Python scripts
- understands variables, loops, lists, and functions

## Exit Standard

The student can convert a problem statement into steps, pseudocode, code, test cases, and a short explanation.

## Session 1 - Algorithms and Pseudocode

Focus:
Learn to think before coding.

Tasks:

- write pseudocode for a leak-alarm decision process
- draw a flowchart for thruster arm and disarm logic
- solve a "maximum of three numbers" problem in plain English before coding

Check Questions:

- What is an algorithm?
- Why is pseudocode useful?
- What are the inputs and outputs of a problem?

Model Answers:

- An algorithm is a clear sequence of steps that transforms input into output.
- Pseudocode is useful because it separates thinking from syntax mistakes.
- Inputs are the data the problem starts with, and outputs are the required results.

Common Student Mistakes:

- coding immediately with no plan
- writing pseudocode that is too vague to execute
- ignoring edge cases like equal values or empty input

## Session 2 - Arrays, Strings, and Dictionaries

Focus:
Use core data structures to represent engineering data cleanly.

Tasks:

- parse a telemetry line such as `depth=1.7,temp=26,leak=false`
- count how many times each mission tag appears in a list
- store sensor names and calibration offsets in a dictionary

Check Questions:

- When is a dictionary better than a list?
- Why should raw telemetry strings be parsed before use?
- What happens if keys are inconsistent?

Model Answers:

- A dictionary is better when values must be accessed by meaningful names.
- Telemetry strings should be parsed first so logic works on validated structured data.
- Inconsistent keys create silent bugs because code reads the wrong field or misses data entirely.

Common Student Mistakes:

- leaving data in raw string form
- mixing data types inside the same structure without reason
- hard-coding field names in many places

## Session 3 - Testing, Complexity, and Mini Challenges

Focus:
Write correct solutions, then reason about efficiency and reliability.

Tasks:

- implement linear search for a target sensor reading
- compare two solutions for finding a maximum value
- write at least 5 test cases for a mission score calculator

Check Questions:

- What makes a test case useful?
- Why is a simpler solution often better for beginners?
- What does time complexity describe?

Model Answers:

- A useful test case checks normal behavior, edge cases, and failure conditions.
- A simpler solution is often better because it is easier to verify, debug, and maintain.
- Time complexity describes how work grows as input size grows.

Common Student Mistakes:

- testing only the happy path
- using advanced patterns they do not understand
- optimizing before proving correctness

## Repeat Sessions

Repeat Session 1 if students still start coding without defining inputs and outputs.
Repeat Session 2 if data representation is messy or inconsistent.
Repeat Session 3 if students cannot write test cases or explain why one solution is simpler.

## Exit Gate

Students pass this level when they can solve a new medium-small problem by:

- identifying inputs and outputs
- writing pseudocode first
- implementing a correct solution
- writing at least 3 valid test cases
- explaining one edge case without mentor help
