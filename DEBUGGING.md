# Debugging notes

## What the code does

The code splits a bill for the number of people

## Baseline evidence

python -m pytest -q has passed as a result

## Hypothesis

rounding issues can create a cent wrong, a 0,5ct does not exist
