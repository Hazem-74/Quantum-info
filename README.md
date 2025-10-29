# Quantum Information Protocols

This repository contains a collection of Jupyter notebooks designed to explore fundamental concepts and practical implementations of Quantum Key Distribution (QKD) protocols, including BB84 and E91. Additionally, it introduces the concept of quantum repeaters for extending quantum communication ranges. The notebooks delve into the theoretical underpinnings of these protocols, provide step-by-step implementations using Qiskit, and analyze their security against common eavesdropping attacks.

## Table of Contents

*   [Project Description](#project-description)
*   [Notebook Summaries](#notebook-summaries)
    *   [1-QKD.ipynb: Quantum Key Distribution Fundamentals](#1-qkdipynb-quantum-key-distribution-fundamentals)
    *   [2-BB84.ipynb: Introduction to BB84 Protocol](#2-bb84ipynb-introduction-to-bb84-protocol)
    *   [3-BB84_protocol_implementation.ipynb: Complete BB84 Protocol Implementation](#3-bb84_protocol_implementationipynb-complete-bb84-protocol-implementation)
    *   [4-BB84_Eve.ipynb: BB84 Protocol Security and Man-in-the-Middle Attack](#4-bb84_eveipynb-bb84-protocol-security-and-man-in-the-middle-attack)
    *   [5-BB84_Eve_implementation.ipynb: BB84 Intercept-Resend Attack Implementation](#5-bb84_eve_implementationipynb-bb84-intercept-resend-attack-implementation)
    *   [6-E91.ipynb: Introduction to E91 Protocol and CHSH Inequality](#6-e91ipynb-introduction-to-e91-protocol-and-chsh-inequality)
    *   [7-E91_protocol_implementation.ipynb: E91 Protocol Implementation](#7-e91_protocol_implementationipynb-e91-protocol-implementation)
    *   [8-E91_protocol_Security.ipynb: E91 Protocol Security Analysis](#8-e91_protocol_securityipynb-e91-protocol-security-analysis)
    *   [Quantum_repeater.ipynb: Quantum Repeater Demonstration](#quantum_repeateripynb-quantum-repeater-demonstration)
*   [Project Requirements](#project-requirements)
*   [Installation](#installation)
*   [Usage](#usage)

## Notebook Summaries

### 1-QKD.ipynb: Quantum Key Distribution Fundamentals

This notebook serves as a foundational introduction to Quantum Key Distribution (QKD). It outlines the general structure of QKD protocols, including the roles of quantum and authenticated classical channels, and details the five essential steps: distributing quantum states, sifting, Quantum Bit Error Rate (QBER) calculation, information reconciliation, and privacy amplification. It differentiates between BB84 (Heisenberg Uncertainty Principle-based) and E91 (Quantum Entanglement-based) protocols and introduces the concept of standard (Z) and Hadamard (X) measurement bases.

### 2-BB84.ipynb: Introduction to BB84 Protocol

This notebook focuses on the BB84 protocol, the first in the history of QKD. It explains the noise-free version of BB84 and then transitions to discussing the challenges posed by real-world noise. It emphasizes the necessity of incorporating steps like Information Reconciliation to make the protocol robust against errors and sets the stage for a more practical implementation.

### 3-BB84_protocol_implementation.ipynb: Complete BB84 Protocol Implementation

This notebook provides a comprehensive implementation of the BB84 protocol, including realistic considerations for noise. It demonstrates:
*   **Qubit Distribution**: Alice prepares qubits with random bits and random Z/X encoding bases, which are sent to Bob via a simulated noisy channel (`NoisyChannel` function). Bob measures with randomly chosen Z/X bases.
*   **Sifting**: Alice and Bob compare their chosen bases and retain only the bits from matching rounds.
*   **QBER Calculation**: A portion of the sifted key is used to calculate the Quantum Bit Error Rate (QBER) to detect eavesdropping or channel noise.
*   **Information Reconciliation**: If QBER is within an acceptable threshold, the Cascade protocol is implemented using iterative bisection to find and correct errors in the key.
*   **BICONF Strategy**: A confidence-building strategy that uses random subset parity checks to ensure the keys are identical and correct any remaining hidden errors.
*   **Privacy Amplification**: The final key is generated using cryptographic hash functions (SHA256 or SHA3_256) with a random seed (salt) to reduce any potential information Eve might have gained.

### 4-BB84_Eve.ipynb: BB84 Protocol Security and Man-in-the-Middle Attack

This notebook discusses the security aspects of the BB84 protocol, particularly focusing on the "Man-in-the-Middle" (MITM) attack. It illustrates how, in the absence of an authenticated classical channel, an eavesdropper (Eve) could impersonate Alice and Bob to establish separate keys with each, compromising their communication. The notebook underscores the critical importance of an authenticated classical channel for the security of QKD.

### 5-BB84_Eve_implementation.ipynb: BB84 Intercept-Resend Attack Implementation

This notebook implements a specific eavesdropping strategy on BB84: the "Intercept-Resend" attack. Eve intercepts qubits sent by Alice, measures them in a randomly chosen basis (as she doesn't know Alice's encoding basis), and then prepares "fake" states based on her measurement results to resend to Bob. The simulation demonstrates that this intervention inevitably introduces a significant Quantum Bit Error Rate (QBER), which allows Alice and Bob to detect Eve's presence and abort the protocol.

### 6-E91.ipynb: Introduction to E91 Protocol and CHSH Inequality

This notebook introduces the E91 protocol, an entanglement-based QKD scheme. It explains the fundamental principles of quantum entanglement, Bell's theorem, and the CHSH inequality. The notebook demonstrates how the violation of the CHSH inequality (where the Bell parameter $S$ reaches $2\sqrt{2}$ for maximally entangled states, exceeding the classical limit of $2$) serves as a powerful indicator of quantum correlations and the absence of eavesdropping.

### 7-E91_protocol_implementation.ipynb: E91 Protocol Implementation

This notebook provides a practical implementation of the E91 protocol using Qiskit. It details:
*   **EPR Pair Distribution**: Alice prepares maximally entangled EPR pairs, keeping one qubit and sending the other to Bob.
*   **Random Measurements**: Both Alice and Bob randomly choose from a specific set of measurement bases (Alice: Z, X, W; Bob: Z, W, V) to measure their respective qubits.
*   **Sifting**: They classically compare their chosen bases. Bits from rounds where bases match form the potential secret key, while rounds with mismatched bases are used to test the CHSH inequality.
*   **CHSH Inequality Test**: The correlation values for specific mismatched basis combinations (ZW, XW, XV, ZV) are calculated, and these are used to compute the $S$ value. An $S$ value near $2\sqrt{2}$ confirms entanglement and security, allowing Alice and Bob to use their matching key bits.

### 8-E91_protocol_Security.ipynb: E91 Protocol Security Analysis

This notebook analyzes the security of the E91 protocol, particularly in a device-independent scenario where a third party (Charlie) generates entangled pairs. It simulates a "Man-in-the-Middle" attack where Eve intercepts both qubits from Charlie, measures them in key-generating bases (Z or W), and substitutes them with fake, unentangled states ($\ket{00}$ or $\ket{11}$). The analysis shows that Eve's interference significantly reduces the CHSH inequality value, causing it to fall below the quantum limit, and introduces mismatches in Alice's and Bob's final keys, thus unambiguously revealing the attack.

### Quantum_repeater.ipynb: Quantum Repeater Demonstration

This notebook conceptually illustrates the mechanism of a quantum repeater for extending the range of quantum communication. It sets up a multi-qubit circuit to demonstrate entanglement generation between adjacent nodes and then performs entanglement swapping. By measuring intermediate entangled qubits in a Bell basis, entanglement is projected between distant, non-adjacent nodes, effectively "repeating" the quantum connection.

## Project Requirements

To run these Jupyter notebooks, you will need:

*   Python 3.x
*   Qiskit (qiskit-terra, qiskit-aer)
*   Jupyter Notebook or Jupyter Lab

## Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Hazem-74/Quantum-info.git
    ```

2.  **Navigate to the project directory**:
    ```bash
    cd Quantum-info
    ```

3.  **Install the required Python packages**:
    ```bash
    pip install qiskit[visualization] qiskit-aer jupyterlab
    ```
    (You can use `jupyter notebook` instead of `jupyterlab` if preferred.)

## Usage

1.  **Start Jupyter**:
    ```bash
    jupyter lab
    # or jupyter notebook
    ```

2.  Your web browser will open to the Jupyter interface. Navigate to the `Quantum info` directory (if you're not already there).

3.  Open any of the `.ipynb` files to view and run the code. It is recommended to follow the notebooks in their numerical order for a progressive learning experience.