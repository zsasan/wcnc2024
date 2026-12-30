# Joint Network Slicing, Routing, and In-Network Computing for Energy-Efficient 6G

[![IEEE WCNC 2024](https://img.shields.io/badge/IEEE-WCNC%202024-00629B)](https://doi.org/10.1109/WCNC57260.2024.10571186)
[![Python](https://img.shields.io/badge/Python-Network%20Simulation-3776AB)](https://www.python.org/)
[![Optimization](https://img.shields.io/badge/Optimization-SCIP-16803C)](https://www.scipopt.org/)
[![arXiv](https://img.shields.io/badge/arXiv-2401.06306-B31B1B)](https://arxiv.org/abs/2401.06306)

Research code accompanying the paper presented at the **2024 IEEE Wireless Communications and Networking Conference (WCNC)**.

**Authors:** Zeinab Sasan, Masoud Shokrnezhad, Siavash Khorsandi, and Tarik Taleb.

[Published paper (DOI)](https://doi.org/10.1109/WCNC57260.2024.10571186) · [Preprint](https://arxiv.org/abs/2401.06306)

## Research overview

This project investigates the joint allocation of communication and computing resources in sliced 6G networks. It compares centralized cloud processing with in-network computation, aiming to admit more service requests while limiting energy and resource costs and respecting end-to-end delay and capacity constraints.

The simulation combines network topology modeling, service-demand generation, mathematical optimization, and heuristic resource allocation.

## Simulation workflow

```mermaid
flowchart TD
    A["Network topology and resource constraints"] --> B["Slice and user demand generation"]
    B --> C["Candidate paths"]
    C --> D["Opt-IN / Opt-C (MILP)"]
    C --> E["WF-JSRIN (heuristic)"]
    C --> F["Random baseline"]
    D --> G["Performance comparison"]
    E --> G
    F --> G
    G --> H["Accepted users · Energy/cost · Bandwidth · Runtime"]
```

## Algorithms

| Method | Description |
| :--- | :--- |
| **Opt-IN** | MILP benchmark allowing computation at intermediate network nodes |
| **Opt-C** | MILP benchmark restricting processing to the cloud |
| **WF-JSRIN** | Water-filling-based heuristic for joint resource allocation |
| **Random** | Randomized resource-allocation baseline |

## Getting started

### Prerequisites

- Python 3.8 or later (as specified in the original repository documentation)
- NetworkX
- PySCIPOpt with a compatible SCIP installation

### Installation

```bash
git clone https://github.com/zsasan/wcnc2024.git
cd wcnc2024
python -m venv .venv
```

Activate the environment:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the Python dependencies:

```bash
python -m pip install networkx pyscipopt
```

If PySCIPOpt installation fails, see its [installation guide](https://pyscipopt.readthedocs.io/en/latest/install.html) for platform-specific SCIP requirements.

### Run the simulation

```bash
python main.py
```

The script generates the network and service demands, evaluates the four allocation approaches, and records the performance metrics in a text output file.

## Code organization

| Function | Responsibility |
| :--- | :--- |
| `static_graph()` | Construct the in-network topology and resource parameters |
| `cloud_graph(G)` | Build the cloud-only topology variant |
| `slice_generator(G, M, users_per_slice)` | Generate slices, users, and candidate paths |
| `solve_ec_model(G, slices, f)` | Solve the MILP formulation |
| `solve_heuristic(G, slices, f)` | Run the proposed WF-JSRIN heuristic |
| `solve_random(G, slices, f)` | Run the randomized baseline |

## Performance metrics

- Number of accepted users
- Total energy/resource cost
- Bandwidth usage
- Execution time

For the mathematical formulation, experimental settings, and published evaluation, please refer to the paper linked above.

## Citation

If you use this code in your research, please cite:

```bibtex
@inproceedings{sasan2024joint,
  author    = {Sasan, Zeinab and Shokrnezhad, Masoud and
               Khorsandi, Siavash and Taleb, Tarik},
  title     = {Joint Network Slicing, Routing, and In-Network Computing
               for Energy-Efficient 6G},
  booktitle = {2024 IEEE Wireless Communications and Networking Conference (WCNC)},
  year      = {2024},
  pages     = {1--6},
  doi       = {10.1109/WCNC57260.2024.10571186}
}
```
