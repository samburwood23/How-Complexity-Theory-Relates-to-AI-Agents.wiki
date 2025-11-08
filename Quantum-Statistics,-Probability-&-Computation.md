
# Quantum Statistics, Probability & Computation

## Introduction
Quantum mechanics introduces a fundamentally different model of probability and statistics.
Instead of classical probabilities, quantum systems evolve through amplitudes which later
collapse into classical outcomes upon measurement.

This matters because computation can exploit these amplitudes to amplify correct answers
and suppress incorrect ones, changing what's feasible in polynomial time.

## Core Concepts

### Superposition
A quantum system can exist in many states simultaneously. Probabilities emerge only
upon measurement.

### Probability Amplitudes
Quantum probabilities are derived from squared amplitudes. Amplitudes can interfere.

### Interference
Constructive interference increases the likelihood of correct outcomes; destructive
interference cancels incorrect paths.

### Entanglement
Non-classical correlations emerge between systems that cannot be described independently.

### Measurement
Measurement forces a quantum state to collapse into a definite classical state, radically
altering the system.

## Why This Matters for Computation
Quantum computation uses interference to reduce search and verification time across large
solution spaces. Where classical computers must explore paths explicitly, quantum systems
explore them in parallel via superposition and eliminate incorrect paths.

## Statistical â€œGapsâ€ & Metaphors
Verification (checking a solution) requires less information than generation (finding one).
Quantum systems show how sampling from many solutions at once may reduce complexity.

## Example Algorithm Sketch (Grover's Insight)
1. Initialize uniform superposition of possible solutions.
2. Amplify amplitude of the correct state.
3. Cancel incorrect amplitudes via interference.
4. Measure.

## Why Engineers Should Care
A probabilistic mindset helps:
- Manage uncertainty robustly.
- Evaluate outcome likelihood vs deterministic guarantees.
- Build adaptive systems.

## Further Reading
- Qiskit Textbook: Measurement
- Nielsen & Chuang: Quantum Computation and Quantum Information