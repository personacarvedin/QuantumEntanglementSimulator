# 🧪 Quantum Entanglement Simulator

A Python-based simulation of fundamental quantum computing concepts, focusing on **qubit states, quantum gates, superposition, and quantum entanglement**.

The project demonstrates how quantum gates transform qubit states and how measurements of entangled qubits produce correlated outcomes. It also visualizes measurement probabilities using Matplotlib.

---

## ✨ Features

- **Quantum States:** Represents the computational basis states \(|0\rangle\) and \(|1\rangle\).
- **Quantum Gates:** Implements basic quantum gates:
  - **Hadamard (H):** Creates superposition.
  - **Pauli-X (X):** Performs a bit-flip operation.
- **Bell State Generation:** Constructs the entangled Bell state:
- **Measurement Simulation:** Simulates measurements of entangled qubits.
- **Probability Visualization:** Uses bar charts to display measurement outcome probabilities.

---

## 🛠️ Technologies Used

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 📦 Requirements

Install the required Python libraries:

```bash
pip install numpy matplotlib
```

---

## ▶️ Running the Project

1. Clone or download this repository.
2. Install the required dependencies.
3. Open the Jupyter Notebook.
4. Run all cells to execute the simulation.

---

## 📊 Sample Output

For the Bell state \(|\Phi^+\rangle\), the expected measurement probabilities are:

```text
Measurement outcome: 0 or 3
Probabilities: [0.5, 0.0, 0.0, 0.5]
```

The measurement outcomes correspond to:

| Measurement | Probability |
|---|---:|
| \(|00\rangle\) | 0.5 |
| \(|01\rangle\) | 0.0 |
| \(|10\rangle\) | 0.0 |
| \(|11\rangle\) | 0.5 |

The results demonstrate the correlation between the two qubits: measurements produce either \(|00\rangle\) or \(|11\rangle\), each with equal probability.

---

## 🎨 Visualization

The simulation generates bar charts to illustrate the probability distribution of measurement outcomes for:

- Bell states
- Custom quantum states (if implemented)

---

## 🚀 Future Improvements

Potential extensions to the simulator include:

- Implementing the CNOT gate.
- Comparing classical and quantum probability distributions.
- Simulating quantum teleportation.
- Supporting additional quantum gates and multi-qubit states.

---

