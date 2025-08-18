<!-- Original Repository Metadata
Repository: Antyos/MARS-F22-Project
URL: https://github.com/Antyos/MARS-F22-Project
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 18:07:59
-->

# Inchbot (0⭐)

## 🌐 Repository Link  
https:// github.com/Antyos /MARS-F 22 -Project  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-Agent systems with physical robots interacting through push-based movement  
- ** Evidence**: Project title "Inchbots" suggests robot coordination; objective focuses on controlling physically linked agents; simulation scripts indicate multi-agent behavior  

## ✍️ Description  
This is a university-level project titled "Inchinbots," developed by AndrewGlick andNathanHampton for the course *Multi-Agent RoboticsSystems* at theUniversityofTexasatDallas inFall20 2 2. The project explores how to control agroup ofphysicallylinkedrobots that canonlymovethrough theirenvironmentbypushingoffeachother. It includes simulations showing different configurations of robotic nodes, such as simple three-node arrangements and five-node setups with dynamic proximity-based connections. Visuals like GIFs demonstrate the interaction between agents in various scenarios.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The project uses MATLAB for simulation and experimentation. It involves creating and testing controllers for multi-agent systems where robots interact by pushing against each other. Key components include:  
- Simulation scripts (`simple_*nodes.m`, `robotarm_*nodesm`) for both regular plotting and the Robotarm platform.  
- Controller implementations (`Inch worm_Controller*_Robo tarm.m`, `_Sim.m`) designed by Nathan Hampton.  
The focus is on developing strategies for coordinating movement in physically coupled systems using push-based interactions.  

The methodology likely involves modeling agent dynamics, defining interaction rules, and implementing control logic to achieve desired formations or behaviors.  

### 📌 Key Technical Concepts  
- Push-based movement mechanics  
- Formation control in multi-agent robotics  
- Dynamic edge creation based on proximity (Δ-Disk model)  
- Integration with simulation environments like Robotarm  

## ⚙️ How toUse  
1. **Clone or Download**: Obtain the repository from [GitHub](https://.github.com/A nt yos/MAR S-F2  2-Proj ect).  
2. **Setup Environment**: Open the folder in MATLAB.  
3. **Initialize Path**: Run ` init.m ` to add required directories to the MATLAB path (necessary for Robotarm scripts).  
4. **Run Simulations**: Execute any of these scripts:  
   - `simple_ * _nodes.m` for basic plotting simulations  
   – `robot arm_ * nodes.m`for Robotarm-based simulations  
    - `Inchworm_Controller*_R obo tarm .m` and `In chworm_Controller *_Sim.m` by Nathan for specific controller tests  

## 👨‍🎓 Citation  
No citationprovided