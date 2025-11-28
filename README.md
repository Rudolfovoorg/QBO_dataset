# Test Instance Repository for QUBO and QBO Problems

This repository contains test instances derived from the **sparsest k-subgraph problem**, provided in two variations:

- **QUBO** (Quadratic Unconstrained Binary Optimization): purely unconstrained binary problems.
- **QBO** (Quadratic Binary Optimization with constraints): includes both linear and quadratic inequality constraints.

## Instance Structure

- All instance files are in **JSON format**.
- Four levels of difficulty (labelled 1–4).
- For each difficulty level, instance sizes vary from **40 to 160 variables**.

------------------------------------------------------------------------------
## TODO
- Compute the missing test instance in the qbo_constrained folder, difficulties 1-4, size 120. The missing instance should be of density 0.25 with k=30.
