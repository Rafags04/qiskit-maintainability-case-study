# Qiskit Maintainability Case Study

This repository contains eight Qiskit circuit examples and recorded measurements
for a case study of quantum software maintainability through static analysis.
The algorithm source code comes from the
[QCRAFT-Scheduler repository](https://github.com/Qcraft-UEx/QCRAFT-Scheduler)
and is preserved without modifications.

The project focuses on source code and circuit structure. It does not include
an algorithm runner, perform simulations, or submit circuits to quantum hardware.

## Repository Contents

- [`quantum_algorithms/`](quantum_algorithms/): Qiskit source files used as analysis inputs.
- [`measurements/measurements.csv`](measurements/measurements.csv): recorded structural measurements, derived ratios, and maintainability rule counts for each example.

## Analyzed Algorithms

The column identifiers below match the algorithm columns in the measurements CSV.

| CSV column | Algorithm | Source file |
| --- | --- | --- |
| `BV` | Bernstein-Vazirani | [Bernstein-Vazirani_Qiskit.py](quantum_algorithms/Bernstein-Vazirani_Qiskit.py) |
| `DJ` | Deutsch-Jozsa | [Deutsch-Jozsa_Qiskit.py](quantum_algorithms/Deutsch-Jozsa_Qiskit.py) |
| `Grover` | Grover search | [Grover_Qiskit.py](quantum_algorithms/Grover_Qiskit.py) |
| `QPE` | Quantum phase estimation | [Phase-Estimation_Qiskit.py](quantum_algorithms/Phase-Estimation_Qiskit.py) |
| `Shor` | Shor | [Shor_Qiskit.py](quantum_algorithms/Shor_Qiskit.py) |
| `Simon` | Simon | [Simon_Qiskit.py](quantum_algorithms/Simon_Qiskit.py) |
| `QT` | Quantum teleportation | [Teleportation_Qiskit.py](quantum_algorithms/Teleportation_Qiskit.py) |
| `TSP` | Traveling salesperson problem | [TSP_Qiskit.py](quantum_algorithms/TSP_Qiskit.py) |

These files are the specific circuit examples under study. Their names identify
the examples; they do not establish that each file implements a complete,
general-purpose solver for the named problem.

## Measurements

The CSV is organized with one measurement per row and one circuit example per
algorithm column. Its first two columns are in Spanish:

- `Medida`: measurement description.
- `Acrónimo técnico`: technical identifier used for the measurement.

The recorded measurements cover:

- Circuit width, depth, unitary gate counts, and gate arity.
- Dependency graph nodes, edges, connected components, and structural index.
- Quantum resources, auxiliary qubits, terminal and intermediate measurements,
  and operations after measurement.
- Functional units, resource sharing, and dependencies between units.
- Parameterization candidates, reuse, and duplicated operation windows.
- Rule opportunities, violations, and violation ratios for analyzability,
  modularity, modifiability, reusability, and testability.

Identifiers such as `Width`, `CD_CAPAS`, and `DEPTH_UQ` represent distinct
measurements. Interpret each value using its row description: declared and used
qubits, unitary gate depth and operation depth, or measurement counts and
retained terminal results are separate concepts.

Some rule categories have zero recorded opportunities. Their zero violation
ratios should be read alongside the corresponding opportunity counts, rather
than treated as evidence that those properties were fully assessed.

## Using the Case Study

1. Select an example from `quantum_algorithms/`.
2. Inspect its source and the corresponding column in `measurements/measurements.csv`.
3. Use the measurement descriptions and technical identifiers to compare the
   recorded values across examples.

Reading the source files and CSV does not require installing Qiskit. The
repository does not include an analysis tool, automated measurement pipeline,
formal metric specification, dependency version pins, or an execution command.
Recomputing the measurements requires a separate analysis workflow with explicit
metric definitions and counting conventions.
