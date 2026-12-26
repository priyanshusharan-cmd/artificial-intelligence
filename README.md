<div align="center">

# 🤖 Artificial Intelligence Laboratory

### BMS College of Engineering, Bengaluru
##### (Autonomous College under VTU Belagavi) | Department of Computer Science and Engineering

<p>
<img src="https://img.shields.io/badge/Language-Python%203-blue?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Course%20Code-23CS5PCAIN-green?style=for-the-badge" />
<img src="https://img.shields.io/badge/Semester-5th-orange?style=for-the-badge" />
<img src="https://img.shields.io/badge/Programs-13-purple?style=for-the-badge" />
<img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge" />
</p>

Python implementations of the **Artificial Intelligence laboratory programs**, covering intelligent agents, search, local search, propositional and first order logic, and adversarial search, following the **23CS5PCAIN** syllabus.

</div>

---

📄 **[View the complete Lab Record (PDF)](record.pdf)**

---

## 👨‍🎓 Student & Course Information

| Student | Details | Course | Details |
|---|---|---|---|
| **Name** | Priyanshu Sharan | **Course Title** | Artificial Intelligence |
| **USN** | 1WA24CS223 | **Course Code** | 23CS5PCAIN |
| **Semester** | 5th Semester | **Credits (L-T-P)** | 4 (3-0-1) |
| **Department** | Computer Science and Engineering | **Faculty** | Dr. Rashmi H |
| **Institution** | BMS College of Engineering | **Environment** | Linux / Windows / macOS |

---

## 📚 Programs

<div align="center">

| Topic | Program | Lab week |
|---|---|:-:|
| [Intelligent agents](intelligent-agents) | [Tic-Tac-Toe game](intelligent-agents/tic-tac-toe) | 1 |
| [Intelligent agents](intelligent-agents) | [Vacuum cleaner agent (simple reflex + goal-based)](intelligent-agents/vacuum-cleaner-agent) | 1 |
| [Uninformed search](uninformed-search) | [8-Puzzle using Depth First Search](uninformed-search/depth-first-search) | 2 |
| [Uninformed search](uninformed-search) | [8-Puzzle using Iterative Deepening Search](uninformed-search/iterative-deepening-search) | 2 |
| [Informed search](informed-search) | [A* search: misplaced tiles heuristic](informed-search/a-star-misplaced-tiles) | 3 |
| [Informed search](informed-search) | [A* search: Manhattan distance heuristic](informed-search/a-star-manhattan-distance) | 3 |
| [Local search](local-search) | [Hill Climbing for N-Queens (4-Queens)](local-search/hill-climbing) | 4 |
| [Local search](local-search) | [Simulated Annealing for 8-Queens](local-search/simulated-annealing) | 5 |
| [Propositional logic](propositional-logic) | [Truth-table enumeration for propositional entailment](propositional-logic/truth-table-enumeration) | 6 |
| [First order logic](first-order-logic) | [Unification in first order logic](first-order-logic/unification) | 7 |
| [First order logic](first-order-logic) | [Forward reasoning in first order logic](first-order-logic/forward-reasoning) | 8 |
| [First order logic](first-order-logic) | [Resolution in first order logic](first-order-logic/resolution) | 9 |
| [Adversarial search](adversarial-search) | [Alpha-Beta Pruning](adversarial-search/alpha-beta-pruning) | 10 |

</div>

> Folders are grouped by topic. Click any topic or program to open its code, README and output.

---

## 🗂️ Repository Structure

```
artificial-intelligence/
├── README.md
├── LICENSE
├── record.pdf
├── intelligent-agents/
│   ├── tic-tac-toe/
│   │   ├── output-1.png
│   │   ├── output-2.png
│   │   └── tic-tac-toe.py
│   └── vacuum-cleaner-agent/
│       ├── output.png
│       └── vacuum-cleaner-agent.py
├── uninformed-search/
│   ├── depth-first-search/
│   │   ├── depth-first-search.py
│   │   └── output.png
│   └── iterative-deepening-search/
│       ├── iterative-deepening-search.py
│       └── output.png
├── informed-search/
│   ├── a-star-misplaced-tiles/
│   │   ├── a-star-misplaced-tiles.py
│   │   └── output.png
│   └── a-star-manhattan-distance/
│       ├── a-star-manhattan-distance.py
│       └── output.png
├── local-search/
│   ├── hill-climbing/
│   │   ├── hill-climbing.py
│   │   └── output.png
│   └── simulated-annealing/
│       ├── output.png
│       └── simulated-annealing.py
├── propositional-logic/
│   └── truth-table-enumeration/
│       ├── output.png
│       └── truth-table-enumeration.py
├── first-order-logic/
│   ├── unification/
│   │   ├── output-1.png
│   │   ├── output-2.png
│   │   └── unification.py
│   ├── forward-reasoning/
│   │   ├── forward-reasoning.py
│   │   └── output.png
│   └── resolution/
│       ├── output.png
│       └── resolution.py
└── adversarial-search/
    └── alpha-beta-pruning/
        ├── alpha-beta-pruning.py
        └── output.png
```

Every program folder also contains a `README.md`.

---

## 🚀 Getting Started

**Requirements:** Python 3.8 or newer. Only the standard library is used, so there is nothing to install.

```bash
git clone https://github.com/priyanshusharan-cmd/artificial-intelligence.git
cd artificial-intelligence

# run any program from its folder, for example:
cd adversarial-search/alpha-beta-pruning
python3 alpha-beta-pruning.py
```

Programs that read input (tic-tac-toe, vacuum cleaner, 8-puzzle, unification, alpha-beta) prompt for it in the terminal. For the 8-puzzle, enter each row as space-separated numbers with `0` for the blank.

---

## 🧠 Topics Covered

| Unit | Topic | Programs |
|:-:|---|---|
| 1 | Intelligent agents, problem solving | Tic-Tac-Toe, Vacuum Cleaner Agent |
| 2 | Uninformed search | DFS, Iterative Deepening Search |
| 2 | Informed search | A* (Misplaced Tiles, Manhattan Distance) |
| 2 | Local search | Hill Climbing, Simulated Annealing |
| 3 | Propositional logic | Truth-Table Enumeration (TT-ENTAILS) |
| 4 | Inference in first order logic | Unification, Forward Reasoning, Resolution |
| 4 | Adversarial search | Alpha-Beta Pruning |

---

## 📖 Reference

Stuart J. Russell and Peter Norvig, *Artificial Intelligence: A Modern Approach*, 3rd Edition, Pearson.

---

<div align="center">

**Priyanshu Sharan** · USN 1WA24CS223
Department of Computer Science and Engineering, BMS College of Engineering, Bengaluru

⭐ If you found this repository useful, consider giving it a star!

</div>
