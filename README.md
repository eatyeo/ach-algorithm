# Analysis of Competing Hypotheses (ACH) - Symbolic Logic Model

## Overview
This repository contains a deterministic Wolfram Language implementation of the Analysis of Competing Hypotheses (ACH) algorithm. It was developed as the foundational symbolic logic layer.

## Ground Truth Calibration
To mathematically verify the architecture, this model is hardcoded and calibrated against the expert-validated **"Death in the Southwest"** case study.

The engine successfully replicates the textbook's weighted inconsistency algorithm, proving that the computational model mirrors established intelligence logic.

## Core Features
* **Principle of Refutation:** The algorithm scores hypotheses based on inconsistency penalties (Consistent = 0, Inconsistent = -1, Highly Inconsistent = -2), identifying the most probable scenario as the one with the least refuting evidence.
* **Evidence Diagnosticity:** Calculates the variance of evidence scores across hypotheses to determine which data points are mathematically useful for decision-making.
* **Mathematica (.nb) Format:** Built entirely in the Wolfram Language for symbolic computation capabilities.

## Acknowledgments and Citations
The data and matrix structure used for the calibration test in this repository are directly transcribed from:
* Beebe, S. M., & Pherson, R. H. (2015). *Cases in Intelligence Analysis: Structured Analytic Techniques in Action* (2nd ed.). CQ Press.
