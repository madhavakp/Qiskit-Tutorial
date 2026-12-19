# Qiskit Tutorial: Quantum Algorithms

A quick introduction to beginners in quantum computing or those wanting to refresh their memory.

I have written a walk through of some basic quantum algorithms and their implementation in Qiskit (with the help of Claude (Anthropic) of course ;)). Each module is followed by some exercises.

Run using 

## Contents

| Notebook | Topic |
| --- | --- |
| '00_qiskit_intro.ipynb' | Basic commands of Qiskit |
| '01_foundations.ipynb' | Superposition, oracles, phase kickback |
| '02_deutsch_jozsa.ipynb' | Deutsch-Jozsa and Bernstein-Vazirani |
| '03_simon.ipynb' | Simon's algorithm with GF(2) post-processing |
| '04_grover.ipynb' | Grover's search and over-rotation |
| '05_shor.ipynb' | QFT, phase estimation and Shor's algorithm (N=15, 21) |
| 'solutions/' | My exercise solutions |

## Setup

Requires [uv] (https://docs.astral.sh./uv/).

```bash
git clone https://github.com/madhavakp/Qiskit-Tutorial.git
cd Qiskit-Tutorial
uv sync
```

Open the notebooks in VS Code or Jupyter and select the `.venv` kernel.

## Author

Dr Madhava Krishna Prasad - physicist (PhD, Newcastle University) working towards a career in quantum technology.