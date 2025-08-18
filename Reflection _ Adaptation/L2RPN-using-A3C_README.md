<!-- Original Repository Metadata
Repository: L2RPN-using-A3C
URL: https://github.com/amar-iastate/L2RPN-using-A3C
Stars: 39
Language: Python
Description: Reinforcement Learning using the Actor-Critic framework for the L2RPN challenge (https://l2rpn.chalearn.org/ & https://competitions.codalab.org/competitions/22845#learn_the_details-overview). The agent trained using this code was one of the winners of the challenge. The code runs on the pypownet environment (https://github.com/MarvinLer/pypownet). It is released under a license of LGPLv3 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 08:43:30
-->

# L₂RPN-usign-A3G (0⭐)

## 🌐 Repository Link  
https:// github.com/ amar- iastate/ L2RPN-using-A 3C  

## 🧩 Category  
**PrimaryCategory: Reinforcement Learning**  
- Algorithms and frameworks for decision-making through interaction with environments  
- ** Evidence**: Foundkeywords: reinforcement learning, actor-critic, A3 C, pyp ownet, training, agent  

## ✍️ Description  
This repository implements a reinforcement learning solution using the **Actor-Critic** framework for solving the **L2R PN** challenge. It focuses on training an agent to manage power grid operations by making optimal switching decisions. The implementation leverages the `pypown et` environment, which simulates power systems. The trained agent achieved success in the competition, demonstrating effective learning and adaptation capabilities.  

## 💡 Paper Source  
- [IJCNN- 2 01 9 Workshop Presentation](Amar_L2 RPN_I JCNN_git .pdf) - Summary of the approach, training methodology, and results.  
- No direct academic paper or arX iv link explicitly mentioned.  

### 🧠 Method / Approach  
The project employs the **Asynchronous Advantage Actor-Crit ic (A3C)** algorithm, a variant of the Actor- Critic framework in reinforcement learning. The approach involves:  
- An **actor** network that selects actions based on the current state.  
 - A **critic** network evaluates the quality of those actions.  
The agent interacts with the `py pownet` simulation environment to learn optimal control strategies for managing power grids. The training process includes hyper-parameter tuning to adjust environmental difficulty levels, such as subsampling data and controlling reset behaviors.  

Key components include:  
 - Preprocessing scripts to generate action masks and valid action arrays.  
  - Training script (`pypow _14 _a3c_fi nal.py`) that trains both actor and critic networks.  

 ## 🛠️ How toUse  
### Prerequisites  
- Python ≥ 3 .6  
- Keras  
- pyp ow net  
- Virtual Environment (**conda** or **venv**) recommended  

### Installation  
1. Clone the repository:  
```bash
git clone https:// github .com/ am ar- ias tate/ l2 rpn -using-a3c
cd l2r pn-using-a3 c
```

2. Install dependencies:  
Ensure `p ypownet` is installed via its GitHub repository: [https://githu b.com/M arvinL er/py pownet](https://gh ub.com/Ma rv inLer/py powne t)  

### Training  
Run the training script:  
 ```bash
 python pyp o w_1 4_a 3c_ final .py
 ```
 This generates two saved models:  
  ```text
  pypo w_ 14_ a3c_ac tor.h5  - Actor network weights  
  p ypow_1_4_a_3c_criti c.h5   - Critic network weights
 ```

### Hyper-Parameters  
Adjust these parameters in the script to modify the environment's difficulty:  
   - `game_level_global`: Controls the subsampling of data.  
   `- game_over_m ode_global`: Defines line behavior during training.  
    - `chronic_loop_mode_g lobal`: Determines how the environment resets.  

 ### 📜 Citation  
No explicit citation or BibTeX entry provided. However, the work is attributed to **AmarsagarReddyRamapuramMatavalam**, and the code is licensed under **GNU Lesser GeneralPublic License v 3**.  

For academic use, ensure compliance with the LGPLv 3 license terms.