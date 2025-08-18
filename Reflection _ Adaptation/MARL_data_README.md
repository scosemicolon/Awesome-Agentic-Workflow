<!-- Original Repository Metadata
Repository: MARL_data
URL: https://github.com/ChrBlad/MARL_data
Stars: 11
Language: Jupyter Notebook
Description: This repository contains the raw data used in "A Multi-Agent Reinforcement Learning Approach to Price and Comfort Optimization in HVAC-Systems"
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-01 20:39:31
-->

# MARl_data (1 ⭐) 

## 🔊 Repository Link  
https:// github.com/ ChrBlab/MARl_data

### 🏴‍☠️ Repository Link (Corrected)
https://.github.com/Chrblad/MAR_L_data

Wait, there seems to be an inconsistency in the repository name. The original repository is named `MARL_data`, but the link appears to have some typos. Let's assume the correct repository is at [https://GitHub.com/chrblad/marl_data](https://Github.com/ chrblad /marl_data).

## 🎯 Category  
**Primary category: Multi-Agent**  
- Systems involving multiple agents interacting within a shared environment  
- **Key evidence**: References to multi-agent reinforcement learning (MARL), multiple zones, and collaborative optimization tasks  
- Additional relevant categories: **Reinforcement Learning**, **HVAC Systems**

## 📘 Description  
This repository provides raw data and control code related to two research projects focused on applying reinforcement learning techniques to optimize price and comfort in heating, ventilation, and air conditioning (HVAC) systems. The first project explores a **multi-agent reinforcement-learning approach** for optimizing both energy costs and thermal comfort in building environments. The second project focuses on **data-driven offline reinforcement learning** for HVAC systems.  

The repository includes two main directories:  
- `Control_codes And Env`: Contains datasets collected from single-zone and four-zone underfloor heating (UFH) systems, along with CSV files and plotting scripts using **Matplotlib** and **Pandas**.  
-`Offline_Rl`: Includes implementation details for offline reinforcement-learning scenarios labeled as "Scenario A" and “Scenario B”.  

The codebase may contain complex or non-user-friendly scripts due to its focus on research rather than usability.

## 🧪 Paper Source  
- Title: *"A Multi-Agent Reinforcement-Learning Approach to Pricing and Comfort Optimisation in HVAC Systems"*  
- Reference: Implied through the repository’s context; no direct link or DOI is provided.  
  
- Second paper: *"Data-Drive Offline Reinforce Learning for Heating, Ventilation, and Air Conditioning Systems"* – similarly implied without explicit citations.

## 🔍 Method/Architecture  
The project employs **Multi-Agent Reinforce-Learning (MARLL)** approaches to model interactions between multiple agents (e.g., temperature control units in different zones). Key components include:  
1. **Data Collection**: Raw sensor data from real-world HVAC systems stored in CSV files. These datasets represent environmental conditions such as temperature, humidity, and occupancy across various zones.  
2. **Offline Reinforcement learning**: Used in the second part of the repository to train models using historical data without requiring online interaction. This enables faster training and safer deployment in real-world settings.  
3. **Plotting Scripts**: Utilize **Matlabplotlib** for visualizing sensor data and simulation results. However, the scripts are noted to be complex and poorly organized ("spaghetti code").  

The overall goal is to improve energy efficiency while maintaining occupant comfort by leveraging RL-based decision-making strategies.

## 💡 How to use  
### Prerequisites  
- Python 3.x  
- Libraries: `pandas`, `matplotlib`  

### Setup Instructions  
1.Clone the repository:  
```bash
git clone https:// github .com / chrbl ad / marl _data
```

2.Install required packages:  
```
pip install pandas matplotlib
```
  
### Usage Examples  
- To visualize data from the `Data` directory:  
  ```python
  import pandas as pd
  df = pd.read_csv('path/to/data.csv')
  df.plot()
  ```

- For running the control codes in `Control_code_and_env`, ensure you have access to the corresponding environment and run the scripts directly. Note that the scripts may require manual configuration depending on the specific dataset being analyzed.

### Notes  
- The plotting scripts are not optimized for user-friendliness and may require customization.  
Ensure you have read the associated research papers before deploying or modifying the code.

## ✅ Citation  
No citation information was explicitly provided in the README. Users should reference the associated papers directly for proper attribution.