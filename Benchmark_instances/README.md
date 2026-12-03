# Solomon-Based Benchmark Instances for the Employee Shuttle Routing Problem with Time Windows (480 Instances)

This repository contains **480 benchmark instances** for the **Employee Shuttle Routing Problem with Time Windows**, generated following the classic design methodology proposed by Marius M. Solomon (1987).

## 📖 Overview

The Vehicle Routing Problem with Time Windows (VRPTW) consists of determining a set of optimal routes for a fleet of capacitated vehicles to service a set of customers within their specified time intervals (time windows), starting and ending at a central depot.

These instances are divided into four distinct structural classes (**C1, C2, R1, and R2**) based on the geographical distribution of customers and the characteristics of the scheduling horizon.

---

## 🗂️ Instance Classes

The dataset is categorized into four primary problem sets, combining **spatial distribution** (Clustered vs. Random) and **scheduling horizon** (Short vs. Long):

| Class | Spatial Distribution | Scheduling Horizon | Vehicle Capacity | Route Length |
| :--- | :--- | :--- | :--- | :--- |
| **C1** | Clustered | Short | Tight / Small | Few customers per route |
| **C2** | Clustered | Long | Large | Many customers per route |
| **R1** | Random (Uniform) | Short | Tight / Small | Few customers per route |
| **R2** | Random (Uniform) | Long | Large | Many customers per route |

### Detailed Breakdown:
* **Clustered Sets (`C1` and `C2`):** Customer coordinates are grouped into distinct geographical clusters. Time windows are generated based on a known feasible cluster-based solution, making them closely aligned with travel times between nearby nodes.
* **Random Sets (`R1` and `R2`):** Customer coordinates are uniformly and randomly distributed across a square grid, resulting in dispersed routing patterns.
* **Type 1 (`C1` and `R1`):** Characterized by a **short scheduling horizon** (narrow depot time window) and relatively small vehicle capacities. Consequently, each vehicle can only service a small number of customers per route, requiring a larger fleet.
* **Type 2 (`C2` and `R2`):** Characterized by a **long scheduling horizon** (wide depot time window) and large vehicle capacities. This allows a single vehicle to service a large number of customers, resulting in fewer, longer routes.

---

## 📚 Reference & Citation

This benchmark dataset is based on the methodology introduced in Marius M. Solomon's seminal paper:

> Solomon, M. M. (1987). Algorithms for the vehicle routing and scheduling problems with time window constraints. *Operations Research*, 35(2), 254–265. https://doi.org/10.1287/opre.35.2.254

If you use these instances in your research, please cite:

```bibtex
@article{solomon1987algorithms,
  title={Algorithms for the vehicle routing and scheduling problems with time window constraints},
  author={Solomon, Marius M.},
  journal={Operations Research},
  volume={35},
  number={2},
  pages={254--265},
  year={1987},
  publisher={INFORMS},
  doi={10.1287/opre.35.2.254}
}
