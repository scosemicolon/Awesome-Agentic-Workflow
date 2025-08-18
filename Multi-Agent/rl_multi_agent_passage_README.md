<!-- Original Repository Metadata
Repository: rl_multi_agent_passage
URL: https://github.com/proroklab/rl_multi_agent_passage
Stars: 40
Language: Python
Description: Repository containing RL environment, model and trainer for GNN demo for ICRA 2022 paper "A Framework for Real-World Multi-Robot Systems\\Running Decentralized GNN-Based Policies"
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Autonomous
Summarized on: 2025-08-01 08:27:45
-->

# Multi-Agents RL Passage Formation for IC RA 220 (0⭐)

## 🌐 Repository Link  
https:// github.com/pr or ok lab / rl _multi_ agent _passage  

## 🧩 Category  
**Primary category: Multi - Agent**  
- Multi - agent systems with mutiple AI entities wor king together  
- **Evi dence**: Found keyword s: multi - agent  
- Additional relevant categories: Orchestr ated, Autonomou s  

## ✍️ Description  
This repo contains the codebase for training a multi - agen t coordination policy described in the pa per titled "A Framew ork for Real - World Multi - Robot Systems Running Dece ntralized G NN - Based Policies". The project focuses on passage formation using reinforcement learning techniques, likely involving decentralized decision making among agents. A supplementary video is provided which demonstrates the system's functionality.  

## 💡 Paper Source  
[A Framework for Rea l - World Mu lti - Robot Syste ms Running Decentra lized G N N - Based Polici es](https:/ /arxiv .org /abs /21  11 .01 77 7)  
- ArXiV link: https ://arxiv.or g/abs / 21   1 2  01   ...  

## 🔧 Method / Approach  
The project employs a decentralized graph neural network (GNN) - based policy framework for multi - robot coordination. It uses a multi-agent reinforcement learning (MARL) approach where agents make decisions based on local observations and interactions, facilitated through a graph structure that captures relationships between agents. The training process involves a PPO (Proximal Policy Optimization) algorithm, as indicated by the presence of `MultiPPO` in the filenames. The system is designed for real-world applications, suggesting robustness and adaptability to dynamic environments.  

### Key Components:
- **Graph Neural Networks (G N N)**: Used to model inter - agent relationships.
- **Decentralized Policies**: Each agent operates independently based on its own perception and communication.
- Multi-Policy Optimization (PPO): Reinforcement learning method used for training.
- ROS2 Integration: Models can be exported for deployment in robotic systems via ROS2.  

---

## 🛠️ How to U se  
### Installation & Setup  
1. Clone the repository with recursive submodules:  
   ```bash
   git clone --recurs ive https:// github .com /pr or ok la b / rl_ mu lt i_ age nt _pa ssag e
   ```
2. Build Docker container for tra ining:  
    ```bash  
    ./build.sh
    ```

### Training  
Run the training script:  
```bash
./run .sh python3 sr c/tr ain .py
```

Training stops automatically after **50 00 iterations**.

### Evaluation  
To evaluate a trained model:  
```
 ./run .s h py thon3 sr cevaluate .py res ults /Mu ltiPPO_s im ple _xxxx /checkp oint_y yyyy y
``  
Replace the path with the actual model checkpoint.

### Model Export  
Export the trained model for ROS2 integration:  
 ```bash 
 ./run.sh p ython3 src /export .py results /Mu lt iPPO_s imp le _xxxx/checkpoi nt_y yyyy
 ``  
The exported TorchScript model is saved in a subfolder and needs manual copying into the ROS 2 project.  

--- 

## 📘 Citation  
If you u se any part o f this code i n your rese arch, please cit e our paper:  

```bibtex
@inproc eedings {blu menk amp20 23 de cen traliz ed gn n,
  titl e = {A Fram ework for Real-Wor ld Multi - R obot Sy stems Ru ning D ecen trali zed GNN - Based Po licies },
  auth or = {Blum enkamp , Jan and Mora d, Stev en and Gie lis, Je nefer and Li , Qingbia o and Pr or ok, Am anda },
  bookt itle = {IEEE Internation al Con ferenc e on Robotic s and Automat ion },
  year = {2019 },
  organizati on = {IE EE }
}
```