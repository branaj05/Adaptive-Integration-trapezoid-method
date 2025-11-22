# Adaptive Integration with the Trapezoid Method

This repository contains a single Python script that demonstrates adaptive numerical integration of a sample function using the trapezoid rule with iterative refinement toward Simpson’s rule accuracy.

## Core Components
- The script sets up base interval parameters (`a`, `b`, `n_slices`) and computes initial step sizes for integration.
- A sample function `f(x) = 100 - x^2` is defined, sampled across the interval, and optionally plotted (plotting code is commented out).
- Integration starts with the trapezoid method via `integ`, accumulating an initial integral estimate over the interval slices.
- An adaptive loop repeatedly halves the step size, recomputes function values, accumulates odd-indexed slice contributions, and updates the integral estimate until the estimated error falls below `1e-6`.

## Output
At completion, the script reports the slice counts between which convergence occurred, the final error bracket, and the estimated integral value.
