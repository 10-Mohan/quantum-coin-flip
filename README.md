# Quantum Coin Flip Using Qiskit

## Project Level
Basic

## 1. Project Introduction
This project demonstrates a simple Quantum Coin Flip using quantum computing concepts and Qiskit.

It uses a single qubit and a Hadamard gate to generate two possible outcomes: 0 and 1.

## 2. Problem Statement
The objective is to simulate a quantum coin flip and observe whether the outcomes 0 and 1 occur with approximately equal probabilities.

## 3. Project Overview
A quantum circuit is created using one qubit and one classical bit. The Hadamard gate is applied to create superposition. The qubit is then measured repeatedly using a quantum simulator.

## 4. Quantum Computing Concepts
- Qubit
- Quantum Superposition
- Hadamard Gate (H)
- Quantum Measurement

## 5. Tools and Technologies
- Python
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## 6. Implementation
1. Installed the required Python libraries.
2. Created a quantum circuit with one qubit and one classical bit.
3. Applied the Hadamard gate.
4. Measured the qubit.
5. Executed the circuit for 2,048 shots.
6. Collected the measurement results.
7. Displayed the results using a histogram.

## 7. Sample Results
Total shots: 2048

- Outcome 0: 1038
- Outcome 1: 1010

The results show approximately equal probabilities for both outcomes.

## 8. Observations
Both outcomes appeared with nearly equal frequencies. This demonstrates the measurement probabilities of a qubit prepared in an equal superposition.

## 9. Challenges
- Installing the required libraries.
- Troubleshooting histogram visualisation.
- Understanding quantum superposition and measurement.

## 10. Conclusion
The project successfully demonstrates a basic quantum coin flip using Qiskit. It provides an introduction to quantum circuits, Hadamard gates, superposition and measurement.

## 11. Future Scope
- Create a three-qubit quantum dice.
- Experiment with different numbers of shots.
- Explore real quantum hardware.

## Note
The experiment uses Qiskit Aer, a classical quantum circuit simulator, rather than a physical quantum computer.