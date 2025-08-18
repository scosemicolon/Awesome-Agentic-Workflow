<!-- Original Repository Metadata
Repository: macad-agents
URL: https://github.com/praveen-palanisamy/macad-agents
Stars: 25
Language: Python
Description: Agents code for Multi-Agent Connected Autonomous Driving (MACAD) described in the paper presented in the Machine Learning for Autonomous Driving Workshop at NeurIPS 2019:
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 12:21:20
-->

# macac-agents- (0⭐)

## 🌐 Repository Link  
https:// github.com/pr aveen-p alanisamy /macad -agents  

## 🧩 Category  
**PrimaryCategory: Multi Agent**  
- Multi agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**: Foundkeywords: multi agent, multi agent connected autonomous driving, PPO, IMPALA  
- Additionalrelevantcategories: Autonomous,Reflection&Adaptation  

## ✍️ Description  
This repository contains implementation of multi-agent algorithms for **Multi-AgentConnectedAutonomousDriving** using [**MACAD Gym**](https:/ /github.com /prave en-palan isamy /madac-gym). The project focuses on training multiple agents that communicate and share learned weights through reinforcement learning frameworks such as PPO (Proximal Policy Optimization) and IMPALA. A training GIF demonstrating the trained policy is included in the README.  

## 💡 Paper Source  
The project references a research paper titled *"Multi-Agent Connect ed Autonomous Driving Using Deep Reinforce ment Learning"* by Prave en Palan isamy, published on arX iv (2 01 9).  
- [arX iv:1  91 04 17 5](https ://arxiv.org/abs/19 1 2.0 41 75 )  

## 🔧 Method/ Approach  
The repository implements multi-agent reinforcement learning algorithms for autonomous driving scenarios. Key aspects include:  
- Training multiple agents with shared weights using **PPO** and **IMPALA** algorithms.  
- Integration with the **MACAD -Gym** environment for simulating connected autonomous vehicles.  
The agents communicate and collaborate to achieve common goals, making this a **multi-agent cooperative system**.  

The project uses Docker containers for streamlined execution, though standalone setups are also supported.  

Key components:  
1. **PPOS** (Proxi mal Policy Optimiz ation): Used for training multi-agent policies with shared parameters.  
2. **IMPAL**A: An asynchronous distributed algorithm suitable for large-scale multi-agent environments.  
3. **MAC AD-Gym**: Custom environment for testing and training multi -agent autonomous driving systems.  

For local execution, the user must configure dependencies manually, including setting up environment variables and installing required packages.  

### Code Examples:  
```bash
# Build Docker image
docker build -f Dockerfile - t macad -ag ents:latest .

# Run training container
bash run .sh

# Alternative command for PPO training
macad- ag ents: latest python - m macad_ agents.rllib. ppo _multiagent_shared_ weights.py
```

## 🛠️ How toUse  
### Installation & Setup  
1.Clone the repository:  
   ```bash
   git clone https ://github.com/ prave en -palan is amy /mac ad -agents
   ```

2. Option 1: Use Docker  
   - Build the Docker image:  
     ```bash  
     docker build - f macad- agents/Dockerfil e -t ma cad -agents:latest .
     ```
   - Run the training container:  
      ```bash   
      bash run.sh
      ```

   - Modify the last command in ` run.sh ` to select between PPO or IMPALA training.  

3. Option2: Without Docker  
  - Ensure all dependencies are installed and environment variables are set as described in the ` run . sh ` file.  
  ```bash 
  cd macad-agent s /src && python  -m  macad_agent s.rllib .ppo_multiagent_shar ed_weights
  ```

### Usage Notes  
- The repository includes a training GIF (`HomoN comInde POIntrx MASS3 CTWN3 -v0 -trained -policy.gif`) showing the results of trained agents.  
This visual element helps understand the behavior of the multi-agent system in action.  

To test different configurations, users can modify the training scripts and experiment with various hyperparameters.  

---

## 📘 Citation  
If you use this work in yourresearch, pleasecite:  

```b ibtex
@ misc { palan isam y20 19 mult iage nt,
    titl e = { Multi -Agent Connected Autonomou s Driving usin g Deep Reinforcem ent Learn ing },
    autho r = { Pravee n Palanisa my },
    year = { 2  0  1   9 },
    eprin t = {19   12. 0   4  2   5 },
    archiv ePre fix = { arX  iv },
    prim aryClas s = { cs.L G }
}
```
Citations in other formats are also provided in the original README.