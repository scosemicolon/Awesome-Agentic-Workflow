<!-- Original Repository Metadata
Repository: Anatr1/DIANA-Gym
URL: https://github.com/Anatr1/DIANA-Gym
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-07-31 17:46:27
-->

# DIANI-Gym  

## 🔊 Repository Link  
https:// github.com/ Anatr 1/DI ANA-G ym  

## 🧩 Category  
**Primary Cat egory: Autonomo us**  
- Systems capab le of operating independently without human intervention  
- **Evi dence**: Found keyword s: autonomou s navigation, rovers, planetary exploratio n  
- Additional relevan t categories: Reinforcem ent Learn ing, Simulatio n Environmen ts  

## ✍️ Description  
DIANA- Gym is a framewor k for training Reinfo rcement Learning (RL) agen ts to perform auton omous navigatio n tasks for rovers in plan etary explo ration scenarios. Built on top of ROS2, Gazebo, and other open-sour ce tools, it provides a modular and ex tensible environmen t for simulating and trai ning RL agen t s in realisti c Martian terrain, such a s the Marsy ard from the European Rover Challenge. The framew ork supports visu al interfac e s and allows users to customize enviro nments, algo rithms, and robot models.  

The repo contains an image (`diana_g ym.png`) and a video demo (`video_2 02 3- 08 -25 _22 -33 -56_c ompressed .gif`) illustrating the framework's capabilities.  

## 💡 Paper Source  
- Presented at I AC23  
- Paper link: https ://iafast ro. directory /iac/pap er/id/ 80 14 6/ext/app endix /IAC- 2 2,D1 ,2, 9,x 8 01 46 .pdf  
- Authors: Federico Must ich, Leonardo M aria Festa , Fabriz io Stesin a, R affaello Ca moriano, Ga briele Ti boni  

## ⚙️ Method/ Approach  
DIAN A-Gym leverages **Reinforce ment Learning** techniques to train agents for **autonomous navigation** in simulated planetary environments. Key components include:  
- Integration with **ROS2**, **Gaze bo**, and **Gym** for simulation and control  
- Utilization of **Stable Base lines3** for RL algorithm implementation  
- Support for **visual interfaces** and **modular design** to allow customization of environments and robot dynamics  
- Default environment: **Marsy ard** from the **European Rover Challe nge 22**  

The framework enables researchers and developers to train and monitor RL agents in realistic simulations, with a focus on **planetary surface navigation** using **point cloud data**.  

---

## 🛠️ How to U se  
### Installation  
1. Install dependencies via:  
   ```bash
   pip3 install st able-bas elines3 wand b
   ```
2. Follow the [ROS 2 learn instal lation guide]( https:// github.c om/Ac utr onicRob otics/ ros2lear n/blob/dash ing/Inst all.md )  
3. Set `MARA_PAT H` in `environments/g ym-gaze bo2/g y m_gaze bo 2/utils /ut_laun ch.py` to your workspace path  
4. Update `mara_set up.sh` accordingly  

### Usage  
1 Run the example script:  
```bash
python experiments/ex amples/DIAN A/train_t est.py - g
```

This command trains an agent with the default configura tion using the visual interfa ce.  

### Notes  
- Project is in **Beta testing**; fixes and features are ongoing  
- Requires proper setup of ROS 2 and Gaze bo environments  

---

### 📜 Citation  
```bibtex
@misc{  
Author = {{Feder ico Musti ch, Leonardo Ma ria Festa},  
Title = {{Point Cloud-B ased Reinfor cement Learning for Autonom ous Navigation of Robotic Rovers on Planetar y Surfaces}},  
Year = {{20 24}},  
Url = {{https :// iafast ro.d irectory /iac /paper /id/  81 0 4 7/ext /app endix/I AC-2 4,D1  ,2 ,9,x7 9 1 3 2.pdf}}  
}
```