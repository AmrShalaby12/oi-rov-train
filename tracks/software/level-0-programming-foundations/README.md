# Software Level 0 - Programming Foundations

## Goal

Take absolute beginners from "I do not know how code works" to "I can write and debug small Python programs on my own."

## Entry Standard

- no coding experience required
- basic computer usage only

## Exit Standard

The student can write small scripts, use variables and loops, split logic into functions, and explain simple bugs.

## Session 1 - Logic, Variables, and Input/Output

Focus:
Understand how a program stores data and executes instructions step by step.

Tasks:

- install Python and run a first script
- write a program that converts meters to centimeters
- write a script that asks for thruster speed and prints a safety warning if it is too high

Check Questions:

- What is a variable?
- What is the difference between input and output?
- Why does program order matter?

Model Answers:

- A variable is a named place that stores a value for later use.
- Input is data the program receives, and output is what it shows or sends back.
- Program order matters because each line depends on the state created by earlier lines.

Common Student Mistakes:

- mixing strings and numbers without conversion
- changing variable names accidentally
- copying code without tracing what each line does

## Session 2 - Conditions, Loops, and Lists

Focus:
Make decisions and repeat actions inside a program.

Tasks:

- write a loop that reads 5 sensor values and prints their sum
- create a safety check that blocks motor start if a leak flag is true
- store three depth readings in a list and print the highest value

Check Questions:

- When should you use a loop?
- When should you use a list instead of separate variables?
- What is an off-by-one error?

Model Answers:

- A loop is used when the same action must happen many times.
- A list is better when values belong to the same group and should be processed together.
- An off-by-one error happens when a loop runs one time too many or one time too few.

Common Student Mistakes:

- forgetting to update loop counters
- writing conditions with the wrong comparison operator
- storing grouped values in many unrelated variables

## Session 3 - Functions, Debugging, and Git Basics

Focus:
Break programs into reusable parts and start working with simple version control.

Tasks:

- write a `clamp(value, low, high)` function
- write a function that returns the average of three depth readings
- create a Git repository, make one clean commit, and explain what changed

Check Questions:

- Why are functions useful?
- What should a good commit message describe?
- What is the first thing to do when a program fails?

Model Answers:

- Functions reduce repetition and make code easier to test and explain.
- A good commit message states the meaningful change, not only that files were updated.
- The first step is to reproduce the failure and identify where actual behavior differs from expected behavior.

Common Student Mistakes:

- writing one huge script with no separation of logic
- debugging by random guessing
- making commits with vague messages like `update` or `fix code`

## Repeat Sessions

Repeat Session 1 if students cannot trace variables through a simple script.
Repeat Session 2 if loop logic or condition logic is still weak.
Repeat Session 3 if students still fear debugging or cannot explain their own code.

## Exit Gate

Students pass this level when they can complete a 20-minute mini challenge:

- read three values
- store them correctly
- process them with a loop or function
- print a correct result
- explain one bug they fixed during the task
