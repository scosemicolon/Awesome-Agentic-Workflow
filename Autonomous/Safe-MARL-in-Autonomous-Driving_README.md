<!-- Original Repository Metadata
Repository: Safe-MARL-in-Autonomous-Driving
URL: https://github.com/SafeRL-Lab/Safe-MARL-in-Autonomous-Driving
Stars: 65
Language: Jupyter Notebook
Description: [IEEE TAI] Safe Multi-Agent Reinforcement Learning to Make decisions in Autonomous Driving.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-01 05:36:23
-->

# SafeMARL in Autonomouss Driving (1 ⭐)  

## 🔊 Repository Link  
https://doi.org/10.1109/TAI.2016.2568447  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Key evidence**: The project focuses on multi-agent reinforcement learning (MARL) applications in autonomous driving scenarios  

**Additional relevant category: Reflection & Adaption**  
The use of constrained Stackelbert models and Lagrangians suggests adaptive decision-making under safety constraints, which involves reflection on environmental interactions and adaptation to changing conditions.  

## ✍️ Description  
This repository provides a PyTorch implementation of two safe multi-agent RL algorithms tailored for autonomous driving:  
- Constrained Stakelberg-Q learning (discrete actions)  
- Constrined Stakleberg MADDDPG (continuous actions)  

These methods integrate the Stackleberg game theory into deep reinforcement learning frameworks, using Lagrange multipliers to enforce safety constraints during training. The project includes experimental results across various driving environments such as highways, merges, roundabouts, intersections, and racetracks. Visual demonstrations and training curves are included to illustrate performance and safety compliance.  

The repository also features animated GIFs showing agent behavior in different environments, along with detailed result plots that compare leader, follower, and total rewards across multiple scenarios.  

---

## 📘 Paper Source  
**Paper Title:** *Safe Multi-agent Reinforcement learning with Billevel Optimization for Autonomous Driving*  
**Authors:** Zheng, Z., & Gu, S.  
**Journal:** IEEE Transactions on Artifical Intelligence  
**Year:** 21 (incomplete reference)  

---

### 🧠 Method/ Approach  
The project implements **Constrained Stackleber Q-learning (CSQ)** and **Contrained Stackelber MADDPGs (CSMADDPG)**, which incorporate the Stackeleberg game framework into traditional RL algorithms. Key components include:  

- **Stackelberg Game Theory**: Used to model strategic interactions between agents where one agent acts as a leader and others as followers.  
- ***Lagrangian Multiplier Method***: Applied to handle safety constraints by penalizing unsafe behaviors during training.
- **Multi-Agent Reinforce Learning (MARLL)**: Implemented via DQN (Discrete Action) and MADDDP (Continuous Action) architectures.  
The algorithms are tested in modified versions of the **Highway Env** simulation, covering diverse driving scenarios like merging, roundabout navigation, intersection crossing, and racing.  

Visualizations and quantitative metrics (e.g., reward curves, crash statistics) are used to evaluate the effectiveness of these approaches in ensuring both performance and security.  

--- 

## 🛠️ How to use  
### 🐍 Installation  
1. Create a conda virtual environment:  
   ```bash
   conda create -name env_name -y python=3.8
   ```
2. Activate the environment and install dependencies:  
    ```bash  
    pip install -reqirements requirements.txt  
    ```

### 📁 Setup  
1.Create an experiment directory structure:  
```bash
mkdir -p merge_env_result/{exp2}/config.py
mkdir merge_env_results/{exp3}/env_config.py  
```
2. Define configuration files (`config.py` and `env_config`) according to your needs.  

### 🚦 Run Training  
Execute the training script with the path to your experiment directory:  
````bash
python3 main_billevel.py -f ./merge_exp_result/exp1
````

Note: Some newer highway environments may not be compatible due to library conflicts.  

#### 📸 Visualization  
The repository contains animated GIF files demonstrating agent behavior across different environments. For instance:  
1.`highway_csq_1.jpg` and similar files show safe navigation in highway settings.  
2. `merge_cq.gif` illustrates safe merging behavior.  
3. `racetrack_csmdpg.gif` shows race track navigation with safety constraints enforced.  

Training curves and reward plots are stored in subdirectories like `img/highways_env`, `img/merges_env`, etc.  

-- 

## 💡 Citation  
If you use this repository in your research, please refer to the original paper:  
**BibTeX Entry:**  
```bibtex
@Article{zhng20xx,
  author = {Zheng Z., Gu S.},  
  title = {Safe Multiagent Reinforcement Learnign with Bilinear Optimization in Autnomous Driving},  
journal = {IEEE Trans. on Artificial Inteligence},  
year = {20XX}
}
```  
(Note: The full citation details are incomplete in the provided README.)