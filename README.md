# 🚌 Solving an Employee Shuttle Routing Problem with Time Windows in the Mining Industry

This repository provides the benchmark instances, real-world case study data, and computational results associated with the research paper **"Solving an Employee Shuttle Routing Problem with Time Windows in the Mining Industry"**.

---

## 🧠 Problem Overview

The **Employee Shuttle Routing Problem with Time Windows (ESRPTW)** arises from real-world industrial workforce transportation in the mining sector, where employees distributed across an urban area must be picked up at designated bus stops and transported to remote mining facilities while adhering to strict shift schedules and vehicle capacity constraints.

The variant addresses three simultaneous decisions:
1. **Stop Selection:** Determining the subset of candidate bus stops to visit.
2. **Passenger Assignment:** Allocating employees to accessible stops according to walking/accessibility and scheduling constraints.
3. **Vehicle Routing:** Designing capacity-feasible routes that visit selected stops within predefined time windows to minimize total routing costs.

In the associated study, we evaluate:
1. A **Mixed-Integer Linear Programming (MILP)** formulation for exact baseline benchmarking.
2. An **Adaptive Large Neighborhood Search (ALNS)** metaheuristic incorporating problem-specific destroy and repair operators tailored for large-scale ESRPTW instances.
3. Two comparative state-of-the-art metaheuristics adapted from closely related routing variants.

---

## 📁 Repository Structure

### `Benchmark_instances/`
Provides the complete set of **480 adapted benchmark instances** evaluated in the computational experiments:
- Derived from classic Vehicle Routing Problem (VRP) benchmarks and adapted to incorporate candidate stop selection, employee-to-stop accessibility matrices, vehicle capacities, and strict pickup time windows.
- `README.md`: Description of instance file formats, parameter definitions, and directory organization.

### `Results/`
Contains the consolidated experimental outputs comparing the MILP formulation, the proposed **ALNS**, and the two competing metaheuristics across all 480 benchmark instances and the real-world case study:
- `Results_ESRPTW.xlsx`: Detailed performance metrics (objective function values, best-known solutions, percentage deviations/gaps, statistical test summaries, and computational runtimes).

---

## 📊 Key Highlights & Findings

- **Superior Metaheuristic Performance:** Across the **480 benchmark instances**, the proposed **ALNS** significantly outperforms both competing metaheuristics with confirmed statistical significance, achieving superior solution quality and convergence speed.
- **Large-Scale Industrial Applicability:** Validated on a real-world mining operation in Brazil serving **7,892 employees**, demonstrating practical scalability and robustness where exact MILP approaches become computationally intractable.
- **Reproducibility:** Full access to all 480 benchmark datasets, real-world case study parameters, and detailed experimental results to support future research in employee shuttle and passenger routing.

---

## 👥 Authors

- **José Abreu Ferreira** — Department of Industrial Engineering, Federal University of Ceará, Ceará, Brazil
- **Ana Letícia S. B. Menezes** — Department of Industrial Engineering, Federal University of Ceará, Ceará, Brazil
- **Jovanna Pinheiro Ferreira** — Department of Industrial Engineering, Federal University of Ceará, Ceará, Brazil
- **Bruno de Athayde Prata** — Department of Industrial Engineering / ENGINE - Group in Industrial Engineering and Computational Intelligence, Federal University of Ceará, Ceará, Brazil (`baprata@ufc.br`)
- **Luciano Perdigão Cota** *(Corresponding Author)* — Vale Institute of Technology, Ouro Preto, Brazil (`luciano.p.cota@itv.org`)

---

## 📖 Citation

If you use the benchmark instances, case study data, or computational results from this repository in your research, please cite:

```bibtex
@article{ferreira2026esrptw,
  title   = {Solving an Employee Shuttle Routing Problem with Time Windows in the Mining Industry},
  author  = {Ferreira, Jos{\'e} Abreu and Menezes, Ana Let{\'\i}cia S. B. and Ferreira, Jovanna Pinheiro and Prata, Bruno de Athayde and Cota, Luciano Perdig{\~a}o},
  year    = {2026},
  note    = {Manuscript submitted for publication}
}
