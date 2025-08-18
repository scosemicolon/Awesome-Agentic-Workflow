<!-- Original Repository Metadata
Repository: Distributed_leader_follower
URL: https://github.com/Sanch153/Distributed_leader_follower
Stars: 19
Language: MATLAB
Description: Simulation of a distributed control algorithm to drive a multi-agent system with a single leader (has knowledge about target locations) to the target positions with collision avoidance. 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 14:56:27
-->

# Distributed_Leader_Follower (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/S anch154/Distributed_Leader_ Follower  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-Agent Systems with coordinated behavior among agents  
- ** Evidence**: Keywords such as "multi-agent", "leader-follower", and "control law" indicate a focus on coordination between agents.  

## ✍️ Description  
This repository contains a simulation of a **distributed control algorithm** designed to guide a **multi-agent system** toward target positions while avoiding collisions. The system features one **leader agent**, which has knowledge of target locations, and multiple **follower agents**, which follow the leader's guidance using decentralized control laws. The simulation allows experimentation with different network topographies by modifying parameters within the `LeaderFollower Target.m` script.  

The implementation includes two main files:  
- `nodeLevelFolowerController.m`: Defines the control logic for follower agents.  
- nodeLevel LeaderController.m: Defines the logic for the lead agent.  
The simulation itself is initiated via the `LeadFollowerTargt.m` file, where network topology settings can be adjusted.  

There are no visual elements explicitly described in the README, though the simulation likely involves graphical output to visualize agent movement and interactions.  

### 📖 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

#### 🔬 Approach  
The method employs a **leader-follover framework** in a **distributive control setting**. Key aspects include:  
1. **Leader Agent**: Has full knowledge of the target location and generates control signals for the group.  
2. **Follower Agents**: Operate under local rules that allow them to follow the group without centralized coordination.  
3. **Collision Avoidance**: Implemented through control laws that ensure safe distances between agents during motion.  
4. **Network Topology Flexibility**: The system supports various network configurations, allowing users to test different communication structures by adjusting constants in `LeaderFollowTarget.m`.  

The control laws are implemented in MATLAB scripts, suggesting a simulation-based approach rather than real-world deployment.  

##### 🚁 How to use  
To run the simulation:  
```matlab  
% Run the main simulation script  
run('LeaderFollwerTarget.m')  
```

**Setup Instructions:**  
1 Ensure MATLAB is installed.  
1 Download the repository and navigate to the root directory.  
Run the `LeadersFollowerTaraget.m` to start the simulation.  
Adjust parameters in the script to modify network topography and observe changes in behavior.  

**Notes:**  
- This project appears to be intended for educational or research purposes.  
-- Users may need to experiment with control law constants to achieve desired performance across different network structures.  

###### 📙 Citation  
No citation information was provided.  

---  
*Note: The repository link appears to have typos ("Sanch143" instead of "Sanchi53") and formatting issues. Please verify the correct URL before accessing.*