# Software Level 3 - AI, ML, and Vision

## Goal

Teach students to use computer vision and simple machine learning in a mission-support role without turning the system into an unreliable black box.

## Entry Standard

- can structure software into modules
- understands basic logging and testing
- can read and transform data

## Exit Standard

The student can collect data, build a small vision pipeline, compare AI and non-AI methods, and justify whether ML should be used.

## Session 1 - Data Collection and Labeling

Focus:
Build good data before building a model.

Tasks:

- collect at least 100 target and non-target images
- define class labels and naming rules
- split data into training, validation, and test sets

Check Questions:

- Why can bad labels ruin a model?
- Why should the test set stay untouched during tuning?
- What is class imbalance?

Model Answers:

- Bad labels teach the model the wrong pattern and create misleading results.
- The test set should stay untouched so it remains a fair final evaluation.
- Class imbalance happens when one class has far more examples than another.

Common Student Mistakes:

- collecting only easy images
- changing labels without updating documentation
- mixing train and test data

## Session 2 - Classical Computer Vision with OpenCV

Focus:
Solve simple underwater perception tasks with transparent methods first.

Tasks:

- build an HSV threshold pipeline for a colored mission target
- clean the mask with erosion or dilation
- detect the largest contour and draw a bounding box

Check Questions:

- Why is HSV often easier than RGB for thresholding?
- What do erosion and dilation help with?
- Why should false positives be measured, not guessed?

Model Answers:

- HSV often separates color and brightness more clearly than RGB for threshold tuning.
- Erosion and dilation help remove noise and close small gaps in masks.
- False positives should be measured because visual confidence can be misleading.

Common Student Mistakes:

- tuning on one image only
- using thresholds with no notes or versioning
- assuming the largest contour is always the target

## Session 3 - Intro ML Inference and Deployment Tradeoffs

Focus:
Use a small model only when it clearly improves mission performance.

Tasks:

- run inference with a lightweight classifier or detector
- compare precision, recall, and latency against the OpenCV baseline
- define a confidence threshold and a fallback behavior

Check Questions:

- What is the difference between precision and recall?
- Why does inference latency matter on an ROV?
- When should a classical vision method stay in place instead of ML?

Model Answers:

- Precision measures how many predicted positives were correct, while recall measures how many real positives were found.
- Inference latency matters because delayed detection can break operator timing and control decisions.
- A classical method should stay in place when it is simpler, faster, and good enough for the mission.

Common Student Mistakes:

- treating model output as certain truth
- ignoring runtime speed and hardware limits
- using ML because it sounds advanced, not because it solves the mission better

## Repeat Sessions

Repeat Session 1 if the dataset is small, biased, or poorly labeled.
Repeat Session 2 if students cannot explain their threshold logic.
Repeat Session 3 if they cannot justify whether ML is actually the right choice.

## Exit Gate

Students pass this level when they can present:

- one documented dataset
- one classical vision baseline
- one simple ML comparison
- one decision on the chosen approach
- one fallback plan when detection confidence drops
