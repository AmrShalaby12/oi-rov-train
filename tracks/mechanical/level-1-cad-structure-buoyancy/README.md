# Mechanical Level 1 - CAD, Structure, and Buoyancy

## Goal

Move students from manual practice into structured ROV design thinking with CAD and buoyancy planning.

## Entry Standard

- understands basic workshop safety and mechanical terms

## Exit Standard

The student can create simple CAD parts, think in modules, and plan buoyancy and manufacturing early.

## Session 1 - CAD Basics and Design Intent

Focus:
Model parts in a way that can be edited and reused.

Tasks:

- create a simple plate or bracket in CAD
- use dimensions and constraints instead of freehand geometry
- rename sketches and features clearly

Check Questions:

- What makes a CAD model parametric?
- Why are constraints important?
- Why should features be named clearly?

Model Answers:

- A CAD model is parametric when key dimensions can be changed intentionally without rebuilding everything.
- Constraints are important because they control geometry behavior and prevent accidental drift.
- Clear feature names help later edits and team handover.

Common Student Mistakes:

- drawing geometry that looks right but is not constrained
- burying important dimensions inside unclear sketches
- making one model too messy to edit safely

## Session 2 - Frame Architecture and Modularity

Focus:
Design the robot so subsystems fit, move, and get serviced properly.

Tasks:

- compare two frame layouts for strength, access, and mounting freedom
- define a mounting grid or standard hole pattern
- leave service access around key components in the CAD layout

Check Questions:

- Why is modularity useful in an ROV?
- Why should service access be considered during design, not after build?
- What happens when the center of the frame is overcrowded?

Model Answers:

- Modularity is useful because damaged or upgraded subsystems can be changed without rebuilding the whole robot.
- Service access should be considered early because crowded layouts become expensive and slow to maintain later.
- An overcrowded frame becomes hard to wire, seal, balance, and repair.

Common Student Mistakes:

- designing only for assembly, not maintenance
- leaving no standard interface for modules
- maximizing compactness at the cost of access

## Session 3 - Buoyancy, Balance, and Manufacturing Planning

Focus:
Connect CAD decisions to water behavior and real fabrication.

Tasks:

- estimate where buoyancy foam should be placed
- create a cut list or manufacturing list for one assembly
- predict how moving one heavy component changes trim

Check Questions:

- What is the difference between center of gravity and center of buoyancy?
- Why should buoyancy be tested early in water?
- Why is a cut list part of design quality?

Model Answers:

- Center of gravity is where weight effectively acts, while center of buoyancy is where buoyant force effectively acts.
- Buoyancy should be tested early because real materials and assemblies differ from ideal estimates.
- A cut list is part of design quality because it turns geometry into a buildable plan.

Common Student Mistakes:

- placing foam anywhere there is space
- ignoring manufacturing tolerances and available stock sizes
- changing layout without updating the build documents

## Repeat Sessions

Repeat Session 1 if CAD edits still break the model easily.
Repeat Session 2 if modularity and access are still weak.
Repeat Session 3 if balance and manufacturing plans are not tied to the model.

## Exit Gate

Students pass this level when they can deliver:

- one clean CAD part
- one simple frame concept
- one buoyancy placement sketch
- one manufacturing list
