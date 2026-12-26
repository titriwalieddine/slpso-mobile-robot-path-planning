# Mobile Robot Path Planning using GA, PSO and SLPSO

## 1. Project Overview

This project is part of the **Proof of Concept (PoC) module – M2 CSC, ENS Paris-Saclay, 2026–2027**.

It focuses on the implementation and experimental evaluation of optimization algorithms for mobile robot path planning.

The project is based on the research paper:

**Li, G. S., & Chou, W. S. (2018).** *Path planning for mobile robot using self-adaptive learning particle swarm optimization.* Science China Information Sciences, 61, 052204.

## 2. Objectives

The main objectives are:

- Understand the mobile robot path planning problem.
- Model a 2D environment containing obstacles.
- Implement a multi-objective path evaluation function.
- Implement Genetic Algorithm (GA).
- Implement Particle Swarm Optimization (PSO).
- Implement Self-adaptive Learning Particle Swarm Optimization (SLPSO).
- Compare the performance of the three algorithms.
- Analyze the quality, convergence and robustness of the generated paths.

## 3. Optimization Criteria

The path planning problem considers three main objectives:

1. **Path length:** minimize the total distance travelled.
2. **Collision risk:** reduce the risk of collision with obstacles.
3. **Path smoothness:** generate smooth trajectories.

## 4. Algorithms

| Algorithm | Description |
|---|---|
| GA | Genetic Algorithm |
| PSO | Particle Swarm Optimization |
| SLPSO | Self-adaptive Learning Particle Swarm Optimization |

The objective is to evaluate their performance under comparable experimental conditions.

## 5. Technologies and Tools

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- SciPy
- Git
- GitHub

## 6. Project Structure

```text
slpso-mobile-robot-path-planning/
├── config/
├── data/
├── notebooks/
├── src/
│   ├── environment/
│   ├── algorithms/
│   ├── optimization/
│   ├── experiments/
│   └── visualization/
├── tests/
├── results/
└── report/
```

See the repository folders for the implementation, experiments, tests and documentation.

## 7. Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/slpso-mobile-robot-path-planning.git
cd slpso-mobile-robot-path-planning
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## 8. Execution

The project will be developed progressively.

Jupyter notebooks will be used to explore the environment, validate the objective function, implement the algorithms and analyze the experimental results.

The final implementation will be available in the `src/` directory.

## 9. Experimental Evaluation

The algorithms will be evaluated and compared using criteria such as:

- Best objective value
- Path length
- Collision risk
- Path smoothness
- Convergence behavior
- Execution time
- Robustness across repeated experiments

Experimental results will be stored in `results/`.

## 10. Version Control

Git is used for local version control, while GitHub hosts the remote repository.

Development will be organized through regular commits to track changes, preserve previous versions and facilitate collaboration.

## 11. References

Li, G. S., & Chou, W. S. (2018). *Path planning for mobile robot using self-adaptive learning particle swarm optimization*. Science China Information Sciences, 61, 052204.

https://doi.org/10.1007/s11432-016-9115-2

---

**Academic Project:** Proof of Concept (PoC)  
**Program:** M2 Industrie du Futur et Systèmes Intelligents – Commande des Systèmes Critiques (CSC)  
**Institution:** ENS Paris-Saclay  
**Academic Year:** 2026–2027
