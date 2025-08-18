<!-- Original Repository Metadata
Repository: SS-MARL
URL: https://github.com/Qeneb/SS-MARL
Stars: 8
Language: Python
Description:  The implementation of Scalable Safe Multi-Agent Reinforcement Learning for Multi-Agent System. 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation, Autonomous
Summarized on: 2025-08-02 00:00:25
-->

# SS-Marl (0⭐)

## 🌐 Repository Link  
https:// github.com/QENEb/ SS-MarL

---

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating in shared environments  
- ** Evidence:** Found keywords like "multi-agent", "MARL", "cooperative navigation", and "multiagent particle environment (MPEG)"  
- Additional relevant categories: **Reflection & Adaptability**, **Autonomous**

---

## ✍️ Description  
SS-Marl is an implementation of * Scalable Safe Mult-Agent Reinforce Learning for multi-agent systems*. It provides a framework for developing safe and scalable multi-agent reinforcement learning algorithms. This project includes modified versions of the Multi-Agent Particle Environment to support various safety-constrained MARL approaches. It supports both cooperative navigation and formation control tasks, demonstrating strong scalability across varying numbers of agents from 3 to 98. The repository contains training scripts, visualization tools, and pre-trained models for quick experimentation.

---

## 💡 Paper Source  
No paper sources were explicitly mentioned in the README or repository metadata.

---

### 🧠 Method / Approach  
SS-MarL focuses on **Safe Multi-Agent RL (MAR)**, enabling agents to learn effective policies while adhering to safety constraints. Key features include:

- **Environment Modifications**: Three distinct environment types are implemented:
  - `Multi Agent Env`: Base environment without cost constraints.
  - **Multi Agent Constrain Env**: Incorporates cost constraints suitable for safe MARL methods.
  − **MultiAgent Graph ConstrainEnv**: Supports variable-sized observations and cost constraints, ideal for advanced SS-Marl implementations.
  
- Algorithms supported include:
  − Basic MARL: MAPPO/MADDPG/MATD3
  − Safe MAR: MACPO/MAPPO-Lagrange
  - SS-MRL itself

- **Scalability**: Demonstrated through zero-shot transfers to scenarios with up to 100 agents, showcasing robustness and adaptability.

- **Visualization Tools**: Includes rendering capabilities and GIF generation for evaluating performance visually.

---

#### 🛠️ How to use  
**Installation Steps:**

1. Create and activate a conda environment:
   ```bash
   conda create -p SSMarl python= 3. 7
   ```
   ``` bash
   cond activate SSmarl
   ```

2. Install dependencies:
   ```
    pip install - r requirements.txt 
   ``

3. Install the package:
   ```
   pip install . 
   ```
   
**Training:**
```bash
cd scripts
python tra_in_mpe py
```

**Testing / Rendering:**
```
cd scripts 
python render mpe py 
```

Set `use render = True` to visualize the environment, and `save gifs = True `to save results.

**Model Management:**
- Save models in `model/` directory for automatic loading during inference.
- Pretrained models are included for immediate testing.

---

⚠️ Note: Some image URLs point to external domains (`anonymous. 4open. scien ce`) which may require access to view visuals directly.

---

💡 **Citation**  
No citation information was provided in the repository. For proper attribution, please refer to the original research paper or contact the authors directly.