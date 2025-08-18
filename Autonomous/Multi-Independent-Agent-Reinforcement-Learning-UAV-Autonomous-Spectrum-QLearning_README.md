<!-- Original Repository Metadata
Repository: Multi-Independent-Agent-Reinforcement-Learning-UAV-Autonomous-Spectrum-QLearning
URL: https://github.com/AlirezaShamsoshoara/Multi-Independent-Agent-Reinforcement-Learning-UAV-Autonomous-Spectrum-QLearning
Stars: 69
Language: Python
Description: An Autonomous Spectrum Management Scheme for Unmanned Aerial Vehicle Networks in Disaster Relief Operations using Multi Independent Agent Reinforcement Learning
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 05:12:57
-->

# An Automatic Spectrum Management System for UAV Networks in Disater Relief Using Multi-Agent Reinforcement Q-Learning (0⭐)

## 🌐 Repository Link  
https:// github.com/ Alirezashamsoshoa ra/Multi -Independent -Agent -Reinforcement -Learning -UAV -Autonomous -Spectrum -QLearning  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed for self-sufficient operation without human intervention  
- **Key evidence**: Keywords like "autonomous", "independent", and "self-tuning" indicate autonomous decision-making capabilities  
- Additional relevant categories: **Reflection & Adaptability**  
  - The system adapts its behavior through reinforcement learning, demonstrating reflective capabilities  

## ✍️ Description  
This project presents an **autonomous spectrum management scheme** for **unmanned aerial vehicle** (UAS) networks operating in **disaster relief operations**. The system addresses the issue of **spectrum scarcity** in UAV networks during critical tasks such as **wildfire monitoring**, **search and rescue**, and **disasters**. It employs **multi-independent agent reinforcement learning** (MARL) to enable UAVs to dynamically allocate and optimize spectrum usage while performing their missions.  

The system includes **diagrams** illustrating the **system model** and **operation hierarchy**, which help visualize the interaction between UAVs and terrestrial networks. Visual results are also included to demonstrate the effectiveness of the proposed approach.  

## 💡 Paper Source  
- [IEEE Article](https:/ /ieeexplo re.ieee .org/ abstract /document /90 46 03 3)  
- Preprint: [ArXiv Paper](https: //arxiv .org /pdf /19 11 .11 34 3.pdf)  

## 🔧 Method/ Approach  
The system uses a **hierarchical control framework** with two main components:  
1. **Central Controller**: Assigns tasks to UAVs considering resource availability and prioritizes affected areas.  
2. **Autonomous UAVs**: Utilize **model-free reinforcement learning (Q-learning)** to independently optimize their positions and improve **throughput** and extend **lifetime**.  

- **Multi-agent reinforcement learning**: Each UAV acts as an independent agent making decisions based on environmental feedback.  
- The system supports multiple operational **modes** (0–4), allowing researchers to compare different strategies including **random allocation**, **base-station selection**, and full **reinforcement learning**.  
  
The proposed solution focuses on **mode 0**, which combines **primary/secondary region search**, **UAV task assignment**, and fully autonomous **Q-learning-based optimization**. 

## 🛠️ How to use  
### Prerequisites  
Ensure the following packages are installed:  
```bash
pip install numpy scipy matplotlib
```  

### Setup & Execution  
1.Navigate to the repository's root directory.  
``` bash
cd path/to/repo
```
2. Modify the `config.py` file to set the mode to 3 (for example):  
``` python
Config_Gener al = { ..., 'Mode' : 0 }
```  
3. Run the simulation:  
 ``` bash
 python main.py 
 ```

### Notes  
- All configurations are defined in `config.p y`.  
- No command-line arguments are required; everything is configured via the script.  
  

## ⚙️ Citation  
To cite this paper, use the following BibTeX entry:  
```
 @article{ shamsos ho ara20 2 0autonomo us,
   title={ An Autonomous Spectru m Management Scheme fo r Unm ann ed A erial V ehicle Netw orks in D isast er Relief Operat ions },
   author={ Shamsos h oara, A l ire za and Af gha h, F at em e h and Raz i, A b ol f az l and M ou s av i, S aj ad and Ash down, J on athan and T urk, K ur t },
   journal={ I EEE Acc ess },
   volume={ 8 },
   pages={ 58 06 4-- 5 80 79 },
   year= { 220 },
   publis her= { I EE E }
 }
```