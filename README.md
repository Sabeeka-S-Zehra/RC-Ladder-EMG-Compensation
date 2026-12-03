# EMG Interference Compensation in Tripolar Cuff Recordings Using RC Ladder Networks

Python simulation of my UCL postgraduate research on recording nerve signals with tripolar cuff electrodes.

## The problem
Nerve (ENG) signals recorded with tripolar cuff electrodes are typically **3–10 µV**, while interference from nearby muscles (EMG) is typically **1–100 mV**, up to ten thousand times larger. An ideal tripolar cuff cancels the EMG, but real cuffs are never perfectly balanced, so interference leaks through. Because the EMG overlaps the neural recording band (500 Hz to 10 kHz), it cannot simply be filtered out afterwards; it must be compensated in hardware.

## My approach
Earlier work used a 20-stage RC ladder to model the electrode–tissue interface. I showed that much simpler **2- and 3-stage RC ladder networks**, connected as a trimming impedance, compensate for cuff imbalance across the whole band without readjustment.

## Key in vitro results (cuff about 20% imbalanced, 200 µA injected EMG current)

| Circuit | Transimpedance | Interference voltage (calculated, V = I × Z) | Reduction |
|---|---|---|---|
| No compensation | ~1 Ω | ~200 µV | – |
| 3-stage RC ladder | ~0.15 Ω | ~30 µV | ~85% (about 6.7×) |
| 2-stage RC ladder | ~0.17 Ω | ~34 µV | ~83% (about 5.9×) |

The 3-stage ladder reduced the electrode imbalance from about 20% to about 3%.

## What this repository will contain
**Simulation:** [rc_ladder_simulation.ipynb](rc_ladder_simulation.ipynb) rebuilds the circuit in Python and reproduces the thesis results.

- A circuit model of an imbalanced tripolar cuff using my measured electrode values
- Simulation of 2- and 3-stage RC ladder compensation across 500 Hz to 10 kHz
- Before-and-after plots of the interference
- Later: automatic selection of ladder values for different patients using machine learning

## Status
Work in progress. Code will be added step by step.

## Reference
S. Zehra, *Electromyogram Interference Reduction in Neural Signal Recording Using Simple RC Compensation Circuits*, MPhil thesis, UCL, 2018. https://discovery.ucl.ac.uk/id/eprint/10047662

