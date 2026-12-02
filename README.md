# Quantum-RL-Adaptive-NPCs
# Quantum Reinforcement Learning (QRL) for Adaptive Full-Dive VR NPCs

### Vision & Role in Full-Dive VR
A truly immersive **Full-Dive Virtual Reality** world requires non-player characters (NPCs) and virtual opponents that do not rely on rigid, pre-scripted behavior trees, but instead learn, adapt, and evolve in real time alongside the human player.

This project implements a **Quantum Reinforcement Learning (QRL) Policy Gradient Agent** in PennyLane. Modeled on a 1-on-1 basketball defensive scenario, a 3-qubit Variational Quantum Circuit learns from scratch through trial-and-error rewards to read a player's offensive direction (Left, Center, Right) and execute optimal defensive positioning.

---

### Training Results & Learning Progression
Starting with randomized quantum gate weights (~33.3% random-guess baseline), the Quantum NPC updates its policy via quantum parameter-shift gradients over 60 training episodes:

| Training Phase | Mechanism | Evaluation Accuracy (30 Unseen Plays) |
| :--- | :--- | :---: |
| **Episode 0 (Untrained)** | Random Quantum Superposition | ~33.3% (Baseline) |
| **Episodes 1–60 (Training)** | Policy Gradient Reward/Penalty Updates | Steady upward convergence |
| **Post-Training Evaluation** | Deterministic Quantum Policy Selection | **100.00%** |

### Key Scientific Takeaway
Using only **3 entangled qubits** (`StronglyEntanglingLayers`), a quantum policy network can map state-action spaces and converge to **100.00% tactical adaptation** in 60 interactions. Scaled to high-dimensional quantum processors, QRL will enable virtual companions and athletic training partners in Full-Dive VR that adapt instantaneously to human biomechanics and strategy.

### Tech Stack
* **Quantum Machine Learning:** PennyLane (`AdamOptimizer`, `StronglyEntanglingLayers`)
* **Scientific Computing & Visualization:** Python, NumPy, Matplotlib

---

### Complete 4-Pillar Full-Dive VR Portfolio
1. **Motor Intent Decoding (Read):** `Quantum-BCI-Motor-Imagery` (EEG classification with QNN/Hybrid models)
2. **Neural Stream Security:** `Quantum-BCI-Neuro-Security-BB84` (Quantum Key Distribution for brainwave privacy)
3. **Sensory Feedback (Write-Back):** `Quantum-Haptics-Sensory-WriteBack` (Quantum Hamiltonian tactile simulation)
4. **Autonomous World Intelligence:** `Quantum-RL-Adaptive-NPCs` (Quantum Reinforcement Learning for adaptive agents)

---

### About the Author
**2.07m (6'9") Basketball Athlete (Targeting NCAA D1 / Stanford & NBA) | Aspiring Quantum Computer Scientist**

Combining elite athletic intuition with quantum computing and neurotechnology to build the next generation of interactive, intelligent Full-Dive VR worlds.
