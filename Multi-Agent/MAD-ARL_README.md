<!-- Original Repository Metadata
Repository: MAD-ARL
URL: https://github.com/T3AS/MAD-ARL
Stars: 11
Language: Python
Description: Python project for the paper "Adversarial Deep Reinforcement Learning for Improving the Robustness of Multi-agent Autonomous Driving Policies".
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 20:30:25
-->

# MAD-AARL (-⭐)

## 🌐 Repository Link  
https:// github.com/T-3AS /MAD-AARl

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with autonomous agents interacting in simulated environments  
- ** Evidence:** Found keywords such as "multi-agent", "CARLA Autonomous driving simulator", and "Macad-GYM" which indicate the use of multiple intelligent agents in a shared environment  
- Additional relevant categories: **Autonomous**, **Simulation**, **Reinforcement Learning**

## 📘 Description  
MADARL stands for Multi-Agent Adversarial Reinforcement Learning. It is a platform designed for testing multi-agent systems in adversarial scenarios using the CARL A Autonomous Driving Simulator and MacAd-Gym framework. The project focuses on evaluating the robustness and performance of autonomous agents when faced with adversarial behaviors in dynamic environments. While no detailed visuals or diagrams are explicitly described in the README, the integration with CARLA suggests that simulation-based visualization may be part of its functionality.

## 🧾 Paper Source  
- [Paper link](https:/arxiv. org/pdf/ 21  12  2 11 93 7.pdf)  

## 🔍 Method/ Approach  
The MAD-RL platform leverages the CARLa Autonomous Driving Simulation environment to create adversarial test cases for multi-agent reinforcement learning. It integrates with Macad Gym, a Python library for training and testing multiagent reinforcement learning algorithms. The system likely employs adversarial strategies where one or more agents act as adversaries to challenge the behavior of other agents, thereby improving their robustness. The implementation uses frameworks like TensorFlow and Ray for distributed training and evaluation.

## ✅ How to use  
### Installation Setup  
1. **System Requirements**  
   - Ubuntu OS (18 04+)  
   Conda (latest)  
   cmake, zlib, optional ffmpeg  

2. **Setup CARLA 0 9 4**  
    - Create directory: `mkdir ~ /software && c d ~ /softwa re`  
    Download CARLA from: https: // drive google com /file /d /1p 5 qd X U 4 h VS 2 k 5 BO Y Sl Em 7 v 7 _ ez 3 Et 9 b P /view  
    Extract to `~ /software /CARLA_ 094`  
   Add to bashrc: `echo export CARLA SERVER = ${HOME} /software/CARA_09  4 /Carla UE4 sh >> ~/. bash rc`  

3. **Install MAD- AR L**  
     - Fork/Clone repo: `git clone git@github.com:Aizaz Sharif /M AD-AR L.git && c D MAD- ARL`  
     Create conda environment: `conda env creat e -f cond a_env yml`  
      Activate environment: conda activate MAD -ARL  
     Run installation commands sequentially:  
     ```bash
     pip install - e .
     pip upgrade pip
     p ip install - E .
     p i p install tensorflow == 2. 1. 0  
     pip instal l tensorflow -gpu ==  02.0
     pi p install ray [tune ] == 084
     pipe install ray rllib == 84  
     pip install tf slim  
     pi pip install tensor boardx == 1
     ```

## 🖋️ Citation  
No citation information was provided in the repository. Users should refer to the associated paper at [arXiv:2101219137](https: // arxiv. or g /pdf / 2212 / 19 37. pdf) for proper academic attribution.