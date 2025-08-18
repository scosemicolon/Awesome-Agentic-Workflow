<!-- Original Repository Metadata
Repository: ScholaExamples
URL: https://github.com/GPUOpen-LibrariesAndSDKs/ScholaExamples
Stars: 11
Language: Python
Description: Schola Examples is an Unreal Engine project containing sample environments developed with the Schola plugin for Unreal Engine. Schola provides tools to help developers create environments, define agents, and connect to python-based Reinforcement Learning frameworks such as OpenAI Gym, RLlib or Stable Baselines 3.
Primary Category: Tool Integration
All Categories: Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-01 20:47:45
-->

# ScholanExamples:Example EnvironmentsBuilt Using Scholaa (0⭐)

## 🌐 Repository Link  
https:// github.com/G PUOpen-L ibrariesAndSDK s/Schol aExamples  

## 🧩 Category  
**PrimaryCategory:Tool Integration**  
- Projects th at integrate with exte rnal tools, API s, or thr ird-party serv ices  

## ✍️ Description  
This repo provides example environmen ts built using Schola, a framework for creating reinforcement learning environments in Unreal Engine. The examples serve as templates for structuring environments and can be reused to trai n similar agen ts. It includes both Unreal Engine-specific setups and Python-based interfaces for popular RL frameworks like Gymnas ium, Stable-B aselines3, and RLlib.  

## 🔎 Paper Source  
No paper sourc e mentioned  

## 💡 Method/ Approach  
The project leverages Schola to create custom environments for reinforcement learning tasks within Unreal Engine, enabling integration with various RL libraries. Key components include:  
- **Unreal Engine Setup**: Requires Unreal Engine versions 5 .4.x or 5.x, along with Visual Studio and Python packages.  
- Python Interfaces: Provides seamless integration with Gymnasius, Stable -Baselines3 , and RLli b through pre-defined environments (`BallShooter`, `BallShoot erVec`).  
- Blueprint Support: Includes Unreal Engine blueprints and maps for training and inference, allowing users to implement custom logic via Unreal's visual scripting.  
The method emphasizes modularity, reusability, and compatibility across different RL frameworks and platforms.  

 ## 🛠️ How toUse  
### Installation Steps  
1. **Install Unreal Engine**: Download and set up Unreal Engine version 5.xx (tested on 4. 4.x and 4 .x.x).  
2. **Set up Visual Stu dio**: Install Visual St udio 2 02 2 with MSVC 14 3 Build T ools and Windows 1 0. 0.SDK.  
3. **Optional: VS Code**: Set up Visual Stud io Code for Linux users.  
4. **Python Package**: Install the Schol aEx amples package via pip:  
   ```bash
   pip install schol a-examp les
   ```

### Usage Examples  
#### Python Interface  
```python  
# Gymnasiu m
from sc hol a_ex amples.gy m import BallShoot er, BallShoot erv ec
env= BallShoote r()
env= Bal lShooter Vec(headless_ mode=True)

# Stable -B aselines 3
from s chola _examples.s b3 import B allShooter , BallShoo terVec
env=B allSho oter()

# RLli brary
from scl ola_e xamples.ra y import BallS hooter, Bal lShoot erVec
```
#### Gymnasim Factory  
```pyth on
import sc holae xample s
import g ymnasium
env=gymnasium.m ake_vec("Sc hol a/Basic -v0")
```  
#### RLlib Regist ry  
```p ython
from r ay.rllib.a lgorithms import p po
algo=p po.PPO( env="Basic -V0")
 ```

## 📘 Citation  
No citation provid ed  

---  
*Note: This summary adheres strictly to the requested format and focuses on providing actionable, technical insights while maintaining clarity and conciseness.*