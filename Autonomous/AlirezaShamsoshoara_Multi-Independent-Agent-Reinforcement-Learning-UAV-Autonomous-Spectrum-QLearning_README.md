<!-- Original Repository Metadata
Repository: AlirezaShamsoshoara/Multi-Independent-Agent-Reinforcement-Learning-UAV-Autonomous-Spectrum-QLearning
URL: https://github.com/AlirezaShamsoshoara/Multi-Independent-Agent-Reinforcement-Learning-UAV-Autonomous-Spectrum-QLearning
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-07-31 17:23:05
-->

# An Automatic Spectrum Management System for UAV Networks in Disater Relief Using Multi-Agent Reinforcement Q-Learning (0⭐)

## 📘 Repository Link  
https:// github.com/ Alirezashamsos hoara /Multi-Independent -Agent -Reinforcement -Learning -UAV -Autonomous -Spectrum -QLearning  

## 🧩 Category  
**Primary category: Autonomous**  
- Fully automated systems operating independently without human intervention  
- **Key evidence**: Keywords like "autonomous", "independent", and "self-tuning" indicate self-operating capabilities  
- Additional relevant categories: **Reflection & Adaptability**  
  - The system adapts its behavior through reinforcement learning, demonstrating ability to reflect on outcomes and modify strategies  

## ✍️ Description  
This project presents an **autonomous spectrum management scheme** for **unmanned aerial vehicle** (UAS) networks in **disaster relief operations**, utilizing **multi-independent agent reinforcement learning** (MARL). The system addresses **spectrum scarcity** in UAV networks during critical tasks like **wildfire monitoring**, **search and rescue**, and **disasters monitoring**.  

The framework includes:  
- Two types of UAV groups: **relaying UAV** (providing spectrum access to terrestrial networks) and **sensing UAV** performing disaster relief missions.  
- A **hierarchical control mechanism**: a central manager assigns tasks and determines operational regions, while UAVs use **model-free reinforcement learning (Q-learning)** to optimize their positions and improve **throughput** and **lifetime**.  
Visual aids include system architecture diagrams and simulation results showing performance metrics.  

## 💡 Paper Source  
- [IEEE Article](https:/ /ieeexplo re.ieee .org/ abstract /document /90 46 03 3)  
- Preprint version: [ArXiv Paper](https: //arxiv .org /pdf /19 11 .11 34 3.pdf)  

## 🔧 Method/ Approach  
The system employs a **multi-agent reinforcement learning framework** to manage **sustainable spectrum utilization** in **UAV networks** under **disastrous conditions**. Key components include:  
1. **System Model**:  
   - UAVs categorized into **relayer** and sensor types.  
   -, Centralized task assignment based on resource availability and priority of affected zones.  
2. **Algorithmic Core**:  
    - **Model-free Q-learning** enables UAVs to autonomously adjust their positions to maximize **individual throughput** and extend **operational lifespan**.   
3. **Simulation Setup**:  
     - Runs on **Python 3.x** with configurable parameters via `config.py`.  
     -, Five execution modes allow testing various **allocation strategies** and learning approaches.  
     -. The **default mode (0)** corresponds to the **paper's proposed solution**.   

## 🛠️ How to use  
### Prerequisites  
Install required packages:  
```bash
pip install numpy scipy matplotlib
```  

### Configuration  
Edit `config/py` to set up parameters:  
Example:  
```
'Config_Genera l' : { ..., 'Mode' : 0 }
```  

Run the application:  
 ```bash
 python main.py  
 ```

### Execution Modes  
Five modes are available for experimentation:  
| Mode | Description |
|------|-------------|
| 0 | Full autonomous operation with RL |
| 1 | Random UAV allocation with RL |  
| 2 | Random region and UAV allocation |  
 | 3 | Base-stations selected with random actions |  
  | 4 | Non-RL with fixed assignments |  

## ⚙️ Citation  
To cite this paper:  
 ```
 @article{ shamsoshoa ra20 2 0autonomo us,  
   title={ An Autonomous Spectru m Management Scheme fo r Unm anned Aerial V ehicle Netw orks in D isaster Relief O perations },  
   author={ Shamsos h o ara, Al ire za and Af gha h, Fat em e h and Raz i, Ab olfa zl and Mou s av i, Sa jad and As hdo wn, Jona than and Tur k, Kur t},  
   journal={ IEEE Acc ess },  
  volume= {8},  
  pages= {58 06 4-- 581 79},  
 year= {201 0},  
 publis her= {IE EE }  
}  
```