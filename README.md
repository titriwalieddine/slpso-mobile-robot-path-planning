# Mobile Robot Path Planning using GA, PSO and SLPSO

## 1. Project Overview

This project is part of the **Proof of Concept (PoC) module — M2 CSC, ENS Paris-Saclay, 2026–2027**.

Its purpose is to reproduce the main experimental methodology of Li and Chou (2018) for mobile robot path planning using GA, PSO and SLPSO.

## 2. Objectives

- Model a 2D environment containing obstacles.
- Implement GA, PSO and SLPSO.
- Generate collision-free trajectories.
- Create an experimental dataset.
- Compare algorithm performance and convergence.
- Apply Ferguson Splines for trajectory smoothing.
- Compare the obtained results with the original article.

## 3. Objective Function

The optimization considers three criteria:

- **L:** Path length.
- **R:** Collision risk.
- **S:** Path smoothness.

$$J = 0.6L + 0.3R + 0.1S$$

The objective is to minimize the global cost while satisfying collision constraints.

## 4. Experimental Dataset

Since the original article does not provide a complete raw dataset, experimental data were generated using Python.

| Parameter | Value |
|---|---|
| Environment | 12 × 12 m |
| Start / Goal | (1, 1) / (11, 11) |
| Population size | 30 |
| Maximum iterations | 150 |
| Dimensions | 5, 10, 15, 20, 25, 30 |
| Algorithms | GA, PSO, SLPSO |
| Runs per configuration | 50 |
| Independent experiments | 900 |

The dataset contains the algorithm, dimension, random seed, fitness, length, collision risk, smoothness, validity, execution time, iterations, trajectories and convergence history.

Two stopping policies are recorded: ArticleStop and Fixed150. The main analysis uses ArticleStop.

[Experimental dataset](results/V05/05_reproduction_dataset.csv)

## 5. Project Versions

| Version | Description |
|---|---|
| V01 | Environment modeling and preliminary experiments |
| V02 | First article reproduction |
| V03 | Improved feasibility and Ferguson Splines |
| V04 | Simplified implementation |
| V05 | Improved reproduction and final implementation |

**V05 is the final version of the project.**

## 6. Repository Structure

```text
slpso-mobile-robot-path-planning/
├── notebooks/
│   ├── 01_environment.ipynb
│   ├── 02_article_reproduction.ipynb
│   ├── 03_improved_reproduction.ipynb
│   ├── 04_simplified_implementation.ipynb
│   └── 05_simplified_article_reproduction.ipynb
├── results/
│   ├── V02/
│   ├── V03/
│   ├── V04/
│   └── V05/
├── report/
│   └── rapport_final.md
├── requirements.txt
└── README.md
```

V01 preliminary results are stored directly in `results/`.

## 7. Tools and Technologies

Python, Google Colab, Jupyter Notebook, NumPy, Pandas,
Matplotlib, SciPy, Shapely, Numba, Git, GitHub and Markdown.

## 8. Execution

Clone the repository:

```bash
git clone https://github.com/titriwalieddine/slpso-mobile-robot-path-planning.git
cd slpso-mobile-robot-path-planning
pip install -r requirements.txt
```

Using Google Colab:

1. Open the V05 notebook.
2. Import the experimental dataset.
3. Set `RUN_EXPERIMENTS = False`.
4. Execute all cells in order.

Set `RUN_EXPERIMENTS = True` to regenerate the experimental dataset.

## 9. Results

The final implementation provides 900 valid trajectories under
the ArticleStop policy according to the implemented collision model.

The main experimental methodology of the article is reproduced,
although numerical differences remain due to modeling and
implementation assumptions.

- [Final notebook](notebooks/05_simplified_article_reproduction.ipynb)
- [Experimental results](results/V05/)
- [Final report](report/rapport_final.md)

## 10. Version Control and AI Assistance

Git and GitHub are used for version control and development tracking.

AI was used to assist with article understanding, implementation,
debugging and documentation.

## 11. Reference

Li, G. S., & Chou, W. S. (2018).
*Path planning for mobile robot using self-adaptive learning particle
swarm optimization.*

Science China Information Sciences, 61, 052204.

https://doi.org/10.1007/s11432-016-9115-2

---

**Author:** Wali Eddine TITRI

**Program:** M2 — Commande des Systèmes Critiques (CSC)

**Institution:** ENS Paris-Saclay

**Academic Year:** 2026–2027
