<!-- Original Repository Metadata
Repository: EGTA-NMARL
URL: https://github.com/instadeepai/EGTA-NMARL
Stars: 18
Language: Python
Description: Experiments for performing empirical game-theoretic analysis of networked system control for common-pool resource management using multi-agent reinforcement learning.
Primary Category: Single Agent
All Categories: Single Agent, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 15:32:43
-->

# EG TA of NMAL for CPR  (0⭐)

## 🌐 Repository Link  
https:// github.com/ instadeephai/ EGTA-NMAL  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Systems involving multiple interacting agents  
- ** Evidence:** Found keywords related to multi-agent reinforcement learning (MARL), cooperator/defector tagging, and algorithm comparisons like IA2C, NA2C  

- ** Additional relevant categories:** Single Agent (due to individual agent evaluation), Reflection & Adaption (agent behavior analysis and adaptation through training and evaluation pipelines)

## ✍️ Description  
This repository implements the codebase for reproductions of experiments described in a paper analyzing networked system control for common-pool resource management using multi-agent deep reinforcement learning. It focuses on simulating an iterated tragedy of thecommons scenario where agents act as valvecontrollers extracting a shared water resource. The project includes training, evaluation, and visualization components such as Schelling diagram plotting. The repository also integrates existing NMARLLibraries for algorithm implementation.

## 📘 Paper Source  
- Title: *A Game-Theoretical Analysis ofNetworked SystemControl forCommon-Pool ResourceManagementUsingMulti-AgentReinforcementLearning*  
- Reference: [Paper link](https:/ /github.com /cts1 98 85 9 /deeprl_n etwork) (code adapted from)  
- Original paper reference is not directly linked here, but the paper is referenced in the README.

## 🔍 Method/ Approach  
The project uses **networked multiagent reinforcement learning** (NMAL) algorithms to simulate interactions among agents competing for a sharedresource. Key aspects include:

- **Environment**: An iterated “tragedies of the Commons” Markov game where agents either take or wait to extract a sharedwater resource.
- **Observations**: Each agent observes `(current-resource value, total taken so far)`
- **Actions**: Agents can choose to 'take' (extract resource) or 'wait' (no action). Taking reduces the resource and provides reward.
-**Regeneration**: Resources regenerate over time unless fully depleted.
- Algorithms implemented include:
  - IA2CL (ia2cl_ind)
  – NA2CL(ia2 cl)
  FPrint (ia 2c fp)
  ConseNet (ma2 c cu)
  DIAL (ma 2 c dial)
  CommNet ( ma2c ic3)
  NeurComm (ma nc)

The pipeline involves training agents, evaluating their restraint, classifying them as cooperators or defectors, and assessing algorithm performance under different ratios of cooperatives and defectors.

## 💡 How toUse  
To use this repository:

1. **Prerequisites**:
   - Install Docker and make
   - Ensure Python and necessary libraries are installed

2. **Build Docker Images**:
```bash
make build 
```

3. **Run Experiments**:
Use `make run` commands to execute various parts of the pipeline including:
- Training agents
- Evaluating agent restraint and tagging
- Testing performance across varying numbers of defectors
- PlottingSchelling diagrams

4. **Customization**:
Adjust configurations using Hydra framework for different experiment setups.

## ⚙️ Citation  
No direct citation information was provided in the repository. However, the paper and its associated code are referenced in detail within the README. For proper academic attribution, refer to the paper cited in the introduction.