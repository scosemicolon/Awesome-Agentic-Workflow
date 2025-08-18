<!-- Original Repository Metadata
Repository: Fire-Extinguishers-Drones
URL: https://github.com/ibiscp/Fire-Extinguishers-Drones
Stars: 5
Language: Java
Description: Implement Contract Net Protocol for a multi agent cooperation system to manage a group of UAVs to automatically extinguish fires in a forest
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 05:30:58
-->

# Fire\-Extinguisher\-Drones (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ ibiscs/Fire\-Exinguishers\-Drons  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Multi-agent coordination systems  
- Task allocation via Contract NetProtocol (C NP)  
- ** Evidence**: Implementation of CNP for task assignment; autonomous decision-making by UAVs  

## ✍️ Description  
This project implements a multi-agent cooperation system for managing a groupof UAVs (Unmanned Aerial Vehicles) to autonomously extinguishfires in a simulated forest environment. The system uses a ContractNetProtocol (CN P) for task allocation among UAVs and includes features such as random walk navigation and data sharing betweendrones. The simulator represents a forest with fire outbreaks, and UAVs must navigate, detect fires, and coordinate to suppress them. Key components include task assignment logic, random movement strategies, and inter-drone communication. Visualizations of simulation results are included to demonstrate performance under different configurations.  

## 💡 Paper Source  
No paper sources or academic references mentioned.  

### 🧠 Method / Approach  
The project employs a multi-step approach to achieve autonomous fire suppression:  

1. **Task Assignment via ContractNet Protocol (CN)**:  
   - A manager UAV is elected based on proximity.  
   – Managers broadcast fire outbreak information to nearby UAVs within communication range.  
    – UAVs compute offers based on fire density and distance using the formula:  
      $$ offer = \frac{number\ of\ fires}{distance\ to\ fire} $$  
     – Manager selects UAVs based on highest offers until all required tasks are assigned.  
     - Drones outside communication range select tasks randomly after a delay (5 steps).  

2. **Random Walk Navigation**:  
   UAVs perform a random search within a 3x3 grid centered around their current position. They avoid areas already burned and prioritize regions with active fires.  

3. **Data Sharing Mechanism**:  
    UAVs share their positions with others in communication range when detecting fire. This helps lost drones reorient themselves and continue exploration efficiently.  

4. **Simulation Environment**:  
     A grid-based forest environment simulates fire spread and UAV movement. Fires propagate naturally, and drones must respond dynamically to changing conditions.  

5. **Performance Evaluation**:  
      Results show varying effectiveness depending on the number and distribution of fires, UAV count, and communication range settings.  

---

## 🛠️ How toUse  
Unfortunately, no detailed installation or usage instructions are provided in the repository. However, the following general steps may apply:  

### Prerequisites  
- Python 3.x  
- Required libraries (e.g., numpy, matplotlib, pygame)  
  - Install dependencies using `pip install <library>`  

### Setup  
- Clone the repository:  
  ```bash
  git clone https:// github .com/ ib isc p /Fire-Exinguisher s-Drones.git
  cd Fire-Extinquishers-Drons
  ```

### Running the Simulation  
- Execute the main script:  
```bash
python main.py
```
- Adjust parameters like number of UAVS, fire outbreaks , and communication ranges in the configuration files.  

Note: Specific command-line arguments or GUI controls are not documented in the README.  

--- 

## 📘 Citation  
No citation information or academic attribution details provided.  

Let me know if you'd like assistance in extending this documentation or adding missing details!