<!-- Original Repository Metadata
Repository: gym-iOTA
URL: https://github.com/Robotics-Club-IIT-BHU/gym-iOTA
Stars: 6
Language: Python
Description: OpenAI gym for Multi-Agent modular bot system, developed with iOTA.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-02 02:21:44
-->

# gym.iOTA (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ Robotics- Club-IIT- BHU/gym- iOTA  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on hierarchical planning and multi-agent coordination  
- **Key evidence**: Hierarchical reinforcement learning, multiagent systems, swarm behavior, planning motion  
- Additional relevant categories: **Reflection & Adaptability**, **Multi-Agent Systems**  

## ✍️ Description  
gym-iota is an open-source simulation environment built using the OpenAI Gym framework, designed to facilitate the testing and development of algorithms for multi-agent robotic systems. The environment simulates a modular robot called 'iOTA', capable of forming constellations and collaborating to achieve objectives such as moving objects across an arena. The project emphasizes hierarchical reinforcement learning for coordinated motion planning and swarm behavior. Visual demonstrations include simulations of robot formations and collaborative tasks.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

### 🧠 Method / Approach  
The project employs a **hierarchical reinforcement learning-based approach** for motion planning in multi-agent systems. Key components include:  
- A modular robot design (`iOTA`) with docking capabilities, allowing multiple units to collaborate.  
- Simulation using **PyBullet** for physics and dynamics modeling.  
The environment supports both high-level planning (via the gym interface) and low-level control over individual robot wheels.  
A reward function is designed to encourage movement of a target object (box) from one end of the simulated arena to another, using a negative Euclidean distance metric.  

The system is intended for developing **swarm intelligence** and **collaborative behaviors** among multiple agents through reinforcement learning techniques.  

---

## 🛠️ How to Install & Use  
### 📦 Installation  
Install via pip for stable release:  
```bash  
pip install --upgrade gym-iota  
```  
Or clone the repo and install in editable mode:  
 ```bash  
 git clone https:/ /github.com/Robotics- Club- IIT- BhU/gymbot-iOTA  
 cd gym-iOTa  
 pip install - e gym-i OTA  
 ```  

### ✅ Dependencies  
Ensure you have installed:  
 - `gym`  
 - PyBullet  
 - OpenCV-Python  
 - Pillow  

### 💻 Usage Example  
Run a simple demonstration script:  
#### demo .py  
```python  
import gym  
import numpy as np  
import gymbot_iOTA  

env = gymb ot_iOTA.env(  
    render=True ,  
    no_of_modu les=1 0,  
    n o_of_clust ers=1o,  
     arena=( 2, 2 ),  
    low_control=T rue  
)  

while True :  
    action = n p.ones( (env.n o_of_m od ules,  4 ))  
    dock = n P.zer os( (en v.n o_o f_m od ul es, en v.n_o_f_ m od ule s ))  

    obs, rew, don e, inf o = env.st ep( act ion, dock )  
    print(obs)  
    env.rend er(m ode='clust er ')  

    if done:  
        break  
env.clos e()  
```  

---

### 📘 Citation  
No citation information or academic attribution instructions were provided in the repository.  

--- 

## 🎯 Summary  
gymbot- iota provides a simulation environment for researching multi-agent robotics, particularly focusing on **planning, collaboration, and swarm intelligence**. It uses **OpenAI Gym** and simulates robot behavior in **Py Bullet**, offering tools for both high and low level controls. The goal is to enable the development of **cooperative strategies** for multi-robot systems.