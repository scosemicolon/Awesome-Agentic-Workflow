<!-- Original Repository Metadata
Repository: iota_simulation
URL: https://github.com/manuelzander/iota_simulation
Stars: 15
Language: Python
Description: A Multi-Agent Simulation Framework and Analysis of the IOTA Tangle - Python implementation and PDF of M.Sc. thesis, Imperial College London 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 17:21:35
-->

# Python IoT Tangle Simulation (0 stars)

## 🌐 Repository Link  
https://.github.com/ Manuelzander/Iota_simulation  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents interacting within a simulated environment  
- **evidence**: Found keyword: "multi-agent" in the README  

## ✍️ Description  
This repository contains a Python-based simulation of the **IOTA TANGLE**, focusing on both single-agent and multiagent scenarios. The simulation aims to model the behavior of the tangle, which is a directed acyclic graph (DAG) structure used by the Iota cryptocurrency protocol. It includes a thesis document that provides detailed insights into the framework and its analysis. The project features visualization tools and test cases for validation.

## 📘 Paper Source  
- Thesis: [A Multi-AgentSimulation Framework andAnalysis of theIOTA Tangel](./Thesis_final.pdf)  
- Author: Manuel Z ander  
- Institution: Imperial CollegeLondon, UnitedKingdom  
- Year:  2 01 8  

## 🔍 Method / Approach  
The simulation uses a **multi-agent system** where agents represent nodes in the IOTATangle. These agents interact according to rules defined in the whitepapers, simulating transactions and consensus mechanisms. The codebase leverages Python and utilizes libraries such as `pygraphviz` for graph visualization. The architecture supports configurable parameters, allowing users to modify simulation settings directly in the `core.py` file. Testing is conducted using `pytest`.

## 🛠️ How to use  
1. **Install prerequisites:**  
   Ensure Python  3 .6 or 3 7 is installed.  
   
2. **Set up environment:**  
```bash
python3 - m pip install v i r t u a l e n v  
python3  - m virtualenv  - p python3  env  
source env/bin activate  
brew install graphv iz  
pip3 install  pygraphaviz  
make  
```

3. **Run the Simulation:**  
Navigate to the root directory and execute:  
``` bash  
python core.py  
```
Modify configurations in `core.p y` as needed.

4. **Test the Code:**  
Use `pytest` to run all tests:  
``bash  
pytest  
``

## ⚙️ Citation  
Cite as:  
_Zander,  W.  M.  (2  0 1  8 ).  A  Multi-Agent  Simulation  Framework  and  Analysis  of  the  IOTA  Tangle  (Unublished  master’s  thesis).  Imperial  College  London,  United  Kingdom._  

For academic use, ensure proper attribution to the author and institution.