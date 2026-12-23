# Quantum-FoodTech-VQE-Antioxidant-Simulator

A hybrid quantum-classical **Variational Quantum Eigensolver (VQE)** simulation predicting the ground-state electronic energy and radical-scavenging stability of **Ascorbic Acid (Vitamin C)** — the food industry's primary natural antioxidant preservative.

## Key Features
* **Jordan-Wigner Mapped 4-Qubit Hamiltonian:** Models electron-electron repulsion and orbital hopping integrals of the enediol active site (`-C(OH)=C(OH)-`) using Qiskit `SparsePauliOp`.
* **UCCSD-Inspired Ansatz & COBYLA Optimization:** Uses a parameterized quantum circuit optimized classically via SciPy.
* **Chemical Accuracy Benchmarking:** Compares VQE ground-state energy against the exact classical Full Configuration Interaction (FCI) limit.
* **3D Interactive Dashboard:** Dual-panel dark-mode Plotly visualization showing the 3D enediol molecular core and real-time VQE convergence curve.

## Results
* **Exact Classical FCI Energy:** `-2.840741 Hartree`
* **VQE Quantum Ground Energy:** `-2.827689 Hartree`
* **Chemical Accuracy Error:** `13.051 mHa`

### 3D Ascorbic Acid & VQE Convergence Dashboard
![3D Ascorbic Acid & VQE Dashboard](newplot.png)

### VQE Optimization Output & Metrics
![VQE Output Metrics](Screenshot%202026-12-24%20004927.png)

## Tech Stack
* Python • Qiskit • Qiskit Aer • SciPy • NumPy • Plotly (3D)

## How to Run
Open `Quantum_FoodTech_VQE-Antioxidant_Simulator.ipynb` directly in Google Colab and run all cells.
