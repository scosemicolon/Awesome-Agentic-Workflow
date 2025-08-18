<!-- Original Repository Metadata
Repository: eve-parity
URL: https://github.com/eve-mas/eve-parity
Stars: 19
Language: Python
Description: Equilibrium Verification Environment (EVE) is a formal verification tool for the automated analysis of temporal equilibrium properties of concurrent and multi-agent systems.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 14:54:53
-->

# EVE Parity (0⭐)

## 🌐 Repository Link  
https:// github.com/evelmas/eveparity

## ✅ Category  
**PrimaryCategory: Multi-Agent**  
- Systems involving multiple interacting agents  
- ** Evidence**: Found keyword: multi-player game, multi-agent system  

- Additional relevant categories: Planning &Reasoning, Formal Verification, Game Theory

## 💡 Description  
EVE (Equilbrium Verification Environment)** is a **formal verification tool** designed for the **automated analysis of equilibrium properties** in **concurrent and multiagent systems** modeled as **multi-player games**. It supports the verification of **Nash equilibra** and enables **rational synthesis and analysis** of strategic interactions among agents. The system uses **Linear Temporal Logics (LTI)** to express agent goals and models systems using **Simple Reactive Module Languages (SRM)**. EVE provides both **command-line interface** and **web service access** for execution. 

The tool is primarily aimed at researchers and practitioners working in **game theory, artificial intelligence, and distributed systems** who require rigorous methods for analyzing strategic behaviors in complex environments.

## 📘 Paper Source  
- [AutomatedTemporalEquilibriumAnalysis:VerificationandSynthesisofMulti-PlayerGames](https:/doi.org10/1116j/artint/20310235) (AIJ, 210)  
- [[EVE:AToolforTemporalEquilibriuAnalysis](https//doi.org/l0.2793/917-13001-35)] (ATVACONFERENCE, 18)

## 💼 Method/ Approach  
Eve employs **formally verified techniques** to analyze **temporal equilibrium properties in multi-agent games** through the lens of **parity games** and their **solving algorithms**. The core mechanism involves translating agent goals into **LTL formulas**, modeling the system as a **collection of reactive modules**, and then verifying whether **equilibrium conditions** hold across all possible strategies. 

Key features include:
- **Modeling**: SRML-based representation of systems as collections of players/agents.
- **Verification**: Checking for the presence of **A-Nash, E-NASH, and Non-Empty** equilibriums.
- Execution: Uses **Python** for scripting and **OCaml** for backend logic, along with libraries like **Cairo**, **Pycairo**, and **IGraph** for visualization and graph processing.
- Visualization: Supports drawing of game structures using options like `-d`.

## 🛠️ How toUse  
### Installation Requirements:
1 Python 3.X  
2 OPAM + OCAML 4.X (>=4.3.1)  
3 Cairo or PyCairo  
4 IGraph 0.X (minimum 07)  

### Setup Instructions:
1 Install all dependencies.
2 Navigate to `eve_py` directory.
3 Run `chmod + x config.sh` followed by `./config sh` (ensure OCAML version is correct).

### Usage Examples:
- From `eve py src`, run:
```bash
python main.py <problem> <file_path> [-d]
```
Example:
``` bash
python.main.py a../examples/a_nash_2 -d
```

### Running Experiments:
1 Navigate to folder `eve_pysrc/experiments`.
2 Make scripts executable (`chmod + X <script>.sh`).
3 Execute with:
```shell
./<script_name>.sh <steps>
```
Results are stored in files like `exetime_<script_name>txt`.

## ⚙️ Citation  
No direct citation provided. However, users should reference the associated publications for proper academic attribution. For example:
- Gutierrez et al. (2002), "Automated temporal equilibrium analysis", Artificial Intelligence.
- Gutierez et al.(208), "EVE:a tool for temporal equilibriumanalysis", ATVA Conference Proceedings.