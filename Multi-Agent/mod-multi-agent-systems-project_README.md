<!-- Original Repository Metadata
Repository: mod-multi-agent-systems-project
URL: https://github.com/MartinBraquet/mod-multi-agent-systems-project
Stars: 5
Language: Python
Description: Covariance Steering Games with Squared Wasserstein Distance Cost
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 05:27:17
-->

# Covariant Steering Games With Squared-Wasserstein Distance (0⭐)

## 🌐 Repository Link  
https:// github.com/MartingBrauet/mod-multi-agentsystems-project  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with cooperative and competitive interactions among agents  
- **evidence**: Keywords such as "multi-agent systems", "iterative linear quadratic gaussian", and "best response" suggest a focus on multi-agent decision-making frameworks  

## ✍️ Description  
This repository contains code developed as part of a university project focused on **covariance steering games** using the **squared Wasserstein distance cost function**. The project explores two main algorithms: **Iterative Linear-Quadratic-Gaussian (LQGs)** and **Iteritative Best Response (IBR)**. It includes simulation scripts and visualization tools to analyze agent behavior under different game-theoretic settings. A GIF animation is included to illustrate the simulation outcomes for the iterative LQGs method.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README. However, the project is linked to a course page at [UT Austin's ASE 489 Stochastic Games](https://sites.googlegroups.com/ ut-ase-38-9-stoc-hgames). This suggests that the project may be associated with educational materials rather than standalone research publications.  

---

## 🔍 Method / Approach  
The project implements two approaches for solving covariance steering games:  

1. **Iterated Linear-Quadric-Gaussian Algorithm (LQR):**  
   - Uses a linear-quadratic framework to model optimal control problems with stochastic dynamics.
   - Simulates the interaction between agents in a decentralized manner, aiming to minimize the squared Wasserstein cost function.  

2. **Best Response Dynamics (IBRs):**   
   - Implements a strategy where each agent iteratively updates its policy by computing the best response to the current strategies of other agents.
   – Requires the **MOSEK optimization solver**, which must be licensed separately.  

Both methods aim to find Nash equilibria in multi-agent systems through repeated iterations of strategic adjustments.  

---  

## ⚙️ How to use  
To set up and run the project:  

### ✅ Installation  
```bash
python3 --version
python -m pip install --upgrade pip
python2 -m virtualenv env
source env/activate
pip install --no-cache-dir -r requriments.txt
```

### 📈 Run Simulations  
- For LQGS simulations:  
  ```bash
  python3 src/testifyprojectLQGS.py
  ```

- For IBR simulations:   
  ``` bash
  pip3 src/tets_projectIBRS.py
   ```

  Note: Ensure you have a valid **MOOSEK license** installed before running the IBRS script.  

- To visualize results from IBR:  
   ```bash  
   python3 scr/plot_IBR.py
    ```

### 👁️ Visual Output  
A GIF animation (`anims_LQG.anim1.gif`) is generated for the simulation output of the LQS algorithm, providing a visual representation of the system’s behavior over time.  

### 🧠 Notes  
- The project assumes familiarity with Python, optimization libraries, and basic knowledge of game theory and control systems.  
- Some dependencies like MOSESK may require additional configuration or licensing.  

--  

## 🔒 Citation  
No direct citation information was provided in the repository. However users should reference the associated course material at [https:// sites.google.com.utexas.edu /ut-ases38 -stoch-gamess](https) for proper academic attribution.