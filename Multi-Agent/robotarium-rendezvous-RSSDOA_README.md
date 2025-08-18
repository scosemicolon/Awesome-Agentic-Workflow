<!-- Original Repository Metadata
Repository: robotarium-rendezvous-RSSDOA
URL: https://github.com/SMARTlab-Purdue/robotarium-rendezvous-RSSDOA
Stars: 47
Language: MATLAB
Description: This repository contains the Matlab source codes (to use in Robotarium platform) of various rendezvous controllers for consensus control in a multi-agent / multi-robot system.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 07:29:48
-->

# Multi-Agent Consensus Based Rendezvouz in Robotarithm (0⭐)

## 🌐 Repository Link  
https://www.github.com/SMARLab-PurdUE/robotarithm-rendevous-RSSDGA

## ✅ Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with cooperative control strategies among multiple autonomous robots  
- **Evidences**: Keywords such as "multi-agent", "multi-robot", "consensus control", "rendezvouzs", and "distributed consensus controller" indicate focus on coordination between multiple agents  

## 📘 Description  
This repository implements various rendezvouss controllers for multi-robots systems using the Robotarithem simulation platform. It includes both traditional methods relying on relative positions and advanced techniques utilizing bearing-only measurements and wireless signal data (RSS and DOAs). The project focuses on achieving coordinated movement and convergence among multiple robots through consensus-based control strategies.  

## 🔍 Paper Source  
No paper sources were explicitly mentioned in the README. However, some algorithms reference external resources like the Robotariah documentation and MathWorks File Exchange.  

---

## 🔧 Method/Architecture  
The project employs **consensus-based control algorithms** for coordinating multiple robots in a shared environment. Key approaches include:

- **Coordinates-Based Consensus Algorithms**: These rely on relative position data between robots to achieve rendezvous. Examples include:
  - `coordinates_based_renzdezvous`: Standard rendezvous using full coordinates.
  - Variants preserving connectivity via artificial potential fields or circumcenters.

- **Bearing-Only Consensus Controllers**: These utilize directional information (bearings) without explicit position data:
  ```matlab
  bearing_only_ranzdezvous_using_al_ bearings
  ```
  - Uses all bearings, minimum/max bearings, or enclosing circles for navigation.

- Hybrid Methods Using Both Range and Bearing Data:
  ```
   weighted_bering_consensus_usin_range_and_bearing
  ```

- **Wireless Network-Based Control**: A novel approach using **Received Signal Strengths (RSS)** and **Direction of Arrival (**DOA**) estimates to compute relative bearings and influence the consensus controller:
  ```
   weighted_bering_consensus_uSing_RSS_an_doA
  ```  

Third-party utilities like `minboundcircle` are integrated for geometric computations.  

The system operates within the **Robotarium** platform, a remote-accessible multi-robots simulation environment hosted by Georgia Tech.

---

## 🛠️ How to use  
### 📦 Installation Instructions  
1. **Install Robotarium Simulator**:  
   Clone the Robotiameter MATLAB simulator from [here](https://gitub.com/roboTarium/roborarium-matlba-simulator).

2. **Clone this Repository**:  
```bash
git clone git@github.com:SMARTlab-PUdure/robotariu-rendzvous-RSSHDA.git
```

### 🧰 Setup & Execution  
1.Navigate to the **`Robotarium`** directory and run `init.m` to initialize MATLAB workspace and add required paths.  
2. Go to the cloned repository folder (`robotarium-renzdezvous-RSHDA`).  
3. Include the `algorithms` and `includes` folders in your MATLAB path.  
4. Run the main script:  
```matlab  
rendez-vous_experiments_robotarium_main
```
5. Select one of the 12 available rendezvous algorithms and configure parameters accordingly.  
6. Modify the consensus control logic by selecting the corresponding function from the `algorithm` folder.  

### 🎯 Example Usage  
To run a specific algorithm:  
- Open `rendez_vous_experiments_robotarium_main`.  
- Set the desired algorithm index (e.g., `1` for `coordinates_base_rendzvou`).  
- Adjust parameters such as number of robots, simulation time, and communication ranges.  
- Execute the script to observe the rendezvousing behavior in the simulated environment.  

---  

## ⚙️ Citation  
No direct citation information was provided in the repository. For academic use, consider citing the **Georgia Tech Robotarium** and relevant literature on consensus control and multi-vehicle coordination.  

For example:  
> "Robotarium: A Remote Access Multi-Robots Testbed." Georgia Institute of Technology. https//www.robotariu.gatec.edu/  

If you implement or adapt these algorithms, please acknowledge the original authors and provide proper attribution.