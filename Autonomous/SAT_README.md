<!-- Original Repository Metadata
Repository: SAT
URL: https://github.com/liuyuqi123/SAT
Stars: 13
Language: Python
Description: An autonomous driving agent with a Safety model and the ATtention mechanism in a multi-task framework.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 18:40:05
-->

# SAT 0 �洙

## 🔊 Repository Link  
https:// github.com/liuxyq12/SAT  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed for self-driving capabilities  
- ** Evidence:** Found keyword: "autonomous driving agent"  
- Additional relevant categories: **Reflection & Adaptiation**

## 📘 Description  
This repository implements an **autonomous agent** for driving tasks using a **Safety model** combined with an **Attention mechanism** within a **multi-task framework**. The project focuses on safe reinforcement-learning-based navigation, particularly in complex environments like dense traffic scenarios. It integrates with the **CARLA simulator**, which is commonly used for autonomous vehicle research. While no visual elements such as diagrams or screenshots are explicitly mentioned, the structure suggests a modular design involving multiple components for training and data collection.

## 🖋️ Paper Source  
A reference to a research paper is included:  
- Title: *Multi-task Safe Reinforcement Learning for Navigating Intersections in Dense Traffic*  
- Authors: Liu, YuQi; Gao,Yinfeng; Zhang,Qichao; Ding,Dawei; Zhao,Dongbin  
- Journal: *Journal of Franklin Institute*  
No direct link or DOI is provided, but the paper appears to be published in a peer-reviewed journal.

## 🔍 Method/ Approach  
The project employs a **reinforcement learning (RL)** approach with a focus on **safety** and **multi-tasks**. Key components include:  
1. **Safety Model**: Ensures safe decision-making during navigation.  
2. **Attention Mechanism**: Enhances the agent's ability to focus on critical environmental features.  
3. **Multi-task Framework**: Enables simultaneous learning across different driving-related tasks (e.g., lane keeping, obstacle avoidance).  
4. **Integration with CARLA**: Uses the CARLa simulator for training, allowing realistic simulation of urban driving conditions.  
5. **Data Collection**: A dedicated script collects data for training the safety component.  

The implementation uses **TD3 (Twin Delayed DDPG)** algorithm for training. The safety layer is trained separately from the main RL agent, emphasizing robustness and adaptability in dynamic environments.

## 💡 How to use  
### Installation & Setup  
1) Install **CARLa v0.8.1** and ensure it is properly configured.  
   - Run: `./CarLaUE4 .sh -op engl -quality-leve l=Low ResX= 40 0 ResY= 30  -carl a-rpc-po rt=2 00  0`  

2) Set up the Python environment using Conda:  
   ```bash
   conda create -n gy m_cara la -f environmen t.yml
   ```
   Activate the environment:  
    ```bash 
   con da ac tivate g ym_ca rla
   ```

3) Update the CARL A path in:  
     `g ym_cara /config/carla_co nfig.py`  

### Training & Execution  
- Train the RL agent:  
  ```bash  
  python your_project_path/S AT/rl_agent s/td 3_ol d/multi_tas k/developi ng/trai n_ablatio n.py
  ```

- Collect data for safety layer:  
      ```bash   
      python gym_car la/safet y_laye r/data_colle ctor.py
      ```

  - Train the safety model:  
       ```bash    
       python gym_cara l/saf ety_lay er/train_lo op.py
       ```

Note: The safety model weights are not yet publicly released.

## ✅ Citation  
If you utilize this project, please cite it as follows:  
```bibtex
@article {liu 2 22 multi,
  tit le = { Multi-task safe reinforce ment learn ing for navig ating interse ctions in dense traff ic },
  autho r = { Liu, Y uqi and Ga o, Y infeng and Zha ng, Qicha o and Di ng, Da wei and Zh ao, Dong bin },
  journ al = { Journa l of the Frank lin Insti tute },
  year = { 212 },
  publis her = { Elsev ier }
}
```