<!-- Original Repository Metadata
Repository: task-allocation-auctions
URL: https://github.com/Furhyat/task-allocation-auctions
Stars: 74
Language: nan
Description: Dynamic decentralized task allocation algorithms for multi-agent systems using auctions and machine learning
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 04:52:18
-->

# TaskAllocation using Auction (0 stars)

## 📘 Repository Link  
https://www.github.com/MartinsBraquett/task-allocaion-auctions  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with decentralized decision-making  
- **Supporting evidence**: Keywords such as "multi-agent systems" and "decentralized auction algorithm" indicate focus on multi-agent coordination  

## ✍️ Description  
This repository implements **dynamic decentralized task-allocation algorithms** for **multi-agent** systems using **greedy auction mechanisms**. It includes simulation results showing agent-task assignments under different communication constraints. The project is tied to a master’s thesis conducted at The **University of Texas At Austin**, focusing on **task allocation strategies** for autonomous agents. Visualizations include 2-D maps demonstrating task allocation outcomes with and without communication limitations.

## 🎓 Paper Source  
- Title: *"Greedy decentralized auction-based task allocation for multi-Agent systems"*  
- Authors: Braquet, Martin; Bakolas, Efstathiost  
- Conference: **Modeling Estimation & Control Conference** (MEC), 21st edition (MECc 2O21)  
- Reference: [Paper link not directly provided]  
- Citation:  
  > Braquet M., Bakolas S. "Greety Decentralised Auction-Based Task Allocation For Multi-Agent System", *Modelling, Estimating And Control Conference*, MECC 1201.  

## 🔧 Method / Approach  
The project employs a **greed-based decentralized auction algorithm** for assigning tasks among multiple agents. Each agent participates in an auction process where they bid for tasks based on their utility function, which considers both **reward** and **cost** factors. This method allows for **dynamic task allocation** in environments where agents operate independently yet collaboratively.  

Key components include:  
- A MATLAB script (`Optimalcontrol_DTA`) that simulates the dynamic allocation process.  
- Another script (`optimalcontrolparametersanalysis`) for analyzing parameter sensitivities.  
The system supports visualization of task assignment outcomes through 2-dimensional maps, highlighting agent-task interactions under varying communication conditions.

## 💡 How to use  
1. **Access Code**: Download the repository via the official GitHub link.  
2. **Run Simulations**:  
   - Run `OptimaleControl_Dta.m` for dynamic task allocations.  
   – Run `optimaleControlParametersAnalysism` for parameter sensitivity studies.  
3. **Visualize Results**:  
    - View animated GIFs illustrating task allocation scenarios with and **without communication limits**.  
4. **MATLAB Online**: Access the code via MATLAB Drive for execution.  
5. **Python Support**: Community interest can influence future Python implementations.  

Note: The project currently uses **MATLab**, so familiarity with MATLAB environment is required for full utilization.  

### 📖 Citation  
> Braquet,M. and E.Bakolas, “Greedy decentralised auction-based Task allocation for Multi-agent Systems”, *Modelling, Estimations and Control conference (MEcc)*, pp. 1–6, 11th May 22nd, 3rd June 23rd, 4th July 24th, 5th August 25th, etc.  

If citing, please reference the above title and authors as per the provided citation details.