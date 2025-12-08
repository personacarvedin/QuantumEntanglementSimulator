
# 🧪 Quantum Entanglement Simulator

This project simulates basic quantum mechanics concepts using Python — specifically **quantum states**, **quantum gates**, and **entangled Bell states**.

It provides a simple way to visualize measurement outcomes of entangled qubits.

---

## 📦 Requirements

Install required libraries:

```bash
pip install numpy matplotlib
````

---

## 🔍 What the Code Does

✔ Defines basic quantum states (`|0⟩` and `|1⟩`)
✔ Implements quantum gates such as:

| Gate         | Meaning                   |
| ------------ | ------------------------- |
| Hadamard (H) | Creates superposition     |
| Pauli-X (X)  | Bit flip (similar to NOT) |

✔ Generates the **Bell state**:

```
(|00⟩ + |11⟩) / √2
```

✔ Simulates measuring the entangled qubits
✔ Visualizes the outcome probabilities using a bar chart

---

## ▶️ Running the Simulation

Simply run all cells in the notebook.

Output example:

```
Measurement outcome: 0 or 3
Probabilities: [0.5, 0.0, 0.0, 0.5]
```

This confirms the qubits are entangled — only **|00⟩** or **|11⟩** appear.

---

## 🎨 Visual Output

The simulation produces bar charts showing the distribution of measurement probabilities for:

* A Bell State
* Optional custom quantum states

---

## 🧠 Extend the Project

Ideas for future improvements:

* Add CNOT gate simulation
* Compare classical vs quantum probability models
* Simulate quantum teleportation

---
