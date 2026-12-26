**English** · [Español](README.md)

<p align="center"><img src="assets/header.svg" alt="A vector moving around the Bloch sphere" width="100%"></p>

# A qubit on the Bloch sphere

Create any single-qubit state, apply H, X, Y and Z gates to it, and watch where it goes. Quantum Computing project (UAX) with Qiskit.

**Author:** Amaia Martín Grande

**[Open the live demo](https://amg00005.github.io/bloch-sphere-qiskit/en.html)**

[![Demo preview](assets/demo.en.png)](https://amg00005.github.io/bloch-sphere-qiskit/en.html)

## What the notebook shows

- Each H, X, Y or Z gate is a half-turn rotation. The state moves along the surface of the sphere and never goes inside.
- As long as you do not measure, everything can be undone: running the sequence backwards recovers the original state with fidelity 1.
- Measuring halfway breaks the state, and there is no way back.
- The global phase does not show on the sphere. The relative phase does.

It also includes an app with controls to try states and sequences. The explanations are in English; code names and printed output are in Spanish.

## How to run it

```bash
pip install qiskit qiskit-aer ipywidgets pylatexenc matplotlib jupyter
jupyter notebook bloch_sequences.en.ipynb
```

Built with Qiskit 2.6.
