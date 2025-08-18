<!-- Original Repository Metadata
Repository: macad-gym
URL: https://github.com/praveen-palanisamy/macad-gym
Stars: 365
Language: Python
Description: Multi-Agent Connected Autonomous Driving (MACAD) Gym environments for Deep RL. Code for the paper presented in the Machine Learning for Autonomous Driving Workshop at NeurIPS 2019:
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous, Multi-Agent
Summarized on: 2025-07-31 23:14:31
-->

# Your code here agent (0 stars)

## 📘 Repository Link  
https:// github.com/pr aveen-p alanisamy /macad -gym  

## 🎯 Category  
**PrimaryCategory: Multi-Agent**  
- Systems involving multiple interacting intelligent agents  
- ** Evidence**: Found keyword: Multi -Agent  
- Additional relevant categories: Autonomous, Reinforcement Learning  

## 💡 Description  
MACAD -Gym is a multi -agent connected autonomous driving (MAC AD) training platform built on the CAR LA Autonomous Driving Simulator. It provides Open AI Gym -compatible learning environments to train deep reinforcement learning (RL) algorithms in various driving scenarios. The platform supports homogeneous/het erogeneous, communicating/non -communicating multi - agent settings and allows easy addition of new environments via JSON -like configurations. The repository includes visualizations, environment scripts, and documentation for setup and usage.  

## ✅ Paper Source  
[MAC AD -G ym](https:/ /arxiv. org/abs /19 11 .04 17 5)  
- Research paper published on arX iv with DOI: 1901. 04275  

## 🔧 Method / Approach  
MAC AD-Gym leverages the Open AI GYM framework to provide standardized interfaces for training multi -agency autonomous driving systems. It integrates with the CARL A simulator to enable realistic driving scenarios where agents can learn through reinforcement learning. The system uses JSON -based configuration files to define different environments, allowing flexibility in setting up heterogeneous and homogeneous agent interactions. Key features include:  
- Support for both single -agent and multi -agents setups  
- Customizable environments with versioned naming conventions  
- Integration with CARLA for simulation-based training  
- Compatibility with any RL library supporting the OpenA I Gym API  

## ⚙️ How toUse  
### Installation  
1. **Option 1 (Quick Install):**  
   ```bash
   pip install mac ad -g ym
   ```

2. **Development Setup:**  
   - Clone the repo:  
     ```bash  
     git clone https: //github.com /praveen -palanisamy/mac ad -gy m.git && c d macad -gy
     ```
   - Create and activate a conda environment:  
      ```bash 
      conda e nv create - f conda _env.yml  
      source activate mac ad-gy m
      ```
   -
   Install the package:  
   `pip inst all -e.`  
   Install CAR LA Python API:  
    `pip instal l carla ==0. 9. 1 3`  

### Running Environments  
To test an environment:  

```bash  
python - m macad _gym.env s.hom o.ncom.ind e.po.in trx.ma.st op_s ign_3 c_town 03  
```

Example of creating an environment in code:  
```python  
import gym  
import maca d_gym  
env = g ym.m ake ("Hom oNcom IndePO Intrx MASS3 CT WN3 -v0")  
```
  
### Training RLAgents  
Any RL library compatible with OpenAI GYM can be utilized. Sample agents are available in the [MAC AD-Ag ents](https: //githu b.com /pra veen -pa lanisam y/mac ad-ag ents) repository.  

### Visualization  
Run environment scripts directly to visualize the simulation.  

---

## 🧾 Citation  
**Paper Reference:**  
[arXiv:19-11-04-17-5](https ://arxiv .org /abs / 1811 0 41 75 )  

**Citation Instructions:**  
If citing this work, please reference the associated research paper. No specific BibTeX entry was explicitly provided in the README.