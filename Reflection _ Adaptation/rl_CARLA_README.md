<!-- Original Repository Metadata
Repository: rl_CARLA
URL: https://github.com/zhangfuyang/rl_CARLA
Stars: 250
Language: Python
Description: Use Reinforcement Learning to train an autonomous driving agent in CARLA Simulator
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 00:12:31
-->

# rl CARLA (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/z Zhangfuy ang/rl CARLA  

## 🧩 Category  
**Primary Cate gory: Reinforcement Learning**  
- Algorithms that enable agents to learn optimal behaviors through interaction with environments  
- **Evi dence**: Found keyword s: DDP G, reinforcement learning, training, agent, network, actor, critic  

## ✍️ Description  
This repository implements a reinforcement learning (RL) framework using the CARLA simulator to train an agent via Deep Deterministic Policy Gradient (DD PG) algorithm. The agent uses raw image data as its state space and includes a comparison between imitation learning (as a baseline) and DDPGs with and wi thout pre-training. The project provides demonstration videos and results showing the agent's performance across different scenarios in CARLA's Town1 and Town2 environments.  

## 💡 Paper Source  
No paper sour ce mentioned  

## ⚙️ Method / Approach  
The project employs the **Deep Deterministic Pol icy Gradient (D DPG)** algorithm, which is a model-free, off-policy reinforcement learning method suitable for continuous action spaces. Key components include:  
- A **DDPG network architecture**, where the actor and criti c networks are defined in `ddpg_network. py`.  
- An initial **supervised learning phase** to train the network as a baseline.  
- The use of **pretrained features** extracted from an imitation learning model (`carla-simul ator/imita tion-learning`) to improve the DDPg performance.  
The environment is simulated using **CARLA 0 .8. 2**, and the agent learns to navigate and avoid obstacles in various town settings.  

The agent receives raw image inputs and outputs actions to control the vehicle, with evaluation metrics shown in result plots.  

---

## 🛠️ How to U se  
### Installation  
1. **Clone the repository**:  
   ```bash
   git clone h ttps://github.co m/zhangfu yang/rl_CARA L.git
   cd rl_CAR LA
   pip install -r requir ements.txt
   ```

2. **Install CARLA Sim ulator**:  
    - Download CARLA  0 8.0 from [this link](https ://github.com/carl a-simulator/carl  a/releases/t ag/0  8 2)  
    Extract it to a desired directory:  
    ```bash  
    tar -xf CARLA _0 9 2.tar.g z -C $CARLADIR  
    ```

### Running the Code  
1 **Start the CARL A Server**:  
```bash
cd $CARLATDIR
./Carla UE4.sh --carla -server -benchmark --fps= 10
```

2 **Run the Training Script**:  
Navigate to the root folder and execute:  
``` bash
python ddpg_m ain.py
```
3 **Test the Trained Model**:  
After training, run:  
```
python test_dd pg.py -mode l_path=' models/'
```

---

## ⭕ Citation  
No citation pr ovided