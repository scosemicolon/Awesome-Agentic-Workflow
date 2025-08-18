<!-- Original Repository Metadata
Repository: Multi-agent-Mapping-and-Surveillance-Using-Webots-Bellmir-Chegdati
URL: https://github.com/Yasouimo/Multi-agent-Mapping-and-Surveillance-Using-Webots-Bellmir-Chegdati
Stars: 5
Language: Jupyter Notebook
Description: Multi-agent cooperative system for mapping and surveillance using e-Puck robots in Webots. Leverages robotics, computer vision, and machine learning for real-time coordination and environment mapping. Enhances mapping accuracy, exploration efficiency, and surveillance coverage compared to single-agent systems. Video Simulation on the link
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Autonomous
Summarized on: 2025-08-02 04:02:42
-->

# CooperativeMultiAgentMappingAndSurveillanceWithePuckWebotsRobots (0⭐)

## 🌐 Repository Link  
https:// github.com/Ya souimo/Mult i-agent-Mapp ing-and-Surveillan ce-Usin g-Web ots-Bel lmir-Ch egdati  

## 🧩 Category  
**PrimaryCategory: Multi-Agent**  
- Multi-agentsystems withmultipleAIentitiesworkingtogether  
- **Evidenc e**: Foundkeywords:multi-agent, cooperative, teamwork, inter-robot communication  
- Additionalrelevantcategories:Autonomous,Planning&Reasoning  

## ✍️ Description  
This project demonstrates a **cooperative multi-agent system** using **ePucc robots** within the **WEBots simulation environment**. The goal is to enable robots to collaboratively map and surveil a maze-like environment. Key features include:  
- Deterministic 3-state navigation for obstacle avoidance  
- Real-time **inter-robots communication** via a **data synchronization system**
- **YOLo v8** object detection for identifying objects like cats (stray objects)  
- A **shared map** that is continuously updated across all agents  
- An **intelligent alarm system** triggered upon detecting unauthorized objects  
The repository contains detailed diagrams illustrating the **team workflow**, **robot workflow**, and **project structure**.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
The project employs a **multi-agent system architecture** where **ePUck robots** work cooperatively to achieve mapping and surveillance objectives. Key technical components include:  

### ① Navigation System  
- Uses a **4-state deterministic navigation algorithm** for path planning and obstacle avoidance.  
- Relies on **wheel encoder odometry** for position tracking.  
  
### ㉑ Object Detection & Alert System  
Uses **YO Lo v8 model** for real-time object detection. If a cat is detected in the environment, an alert is triggered.  

### Ⓢ Inter-RobotCommunication  
- Implements a **distributed file-based synchronization system**, allowing robots to share and merge their maps in real time.  
  - Each robot periodically saves its map and status to a common file.  
    - Then, it reads and integrates data from other robots to maintain an updated global map.  

#### Code Highlights  
```python  
# Robot initialization  
self.robot=Robot()  
self.leftmotor=self.robot.getDe vice("leftwheelmotor")  
self.senso rs=[self.robot.ge tDevice(f"ps{i}")fori inrange(8)]  

# Map updating logic  
self.updatepose() # Updates position (xy) andorientation  
sensorvalues=[s.getValue ()fors inself.sens ors]  
self.mapping.upda te_map_from_sensor s(self.position,self.orientation,sensorvalues)  

# Data synchronization  
self.sync_data() # Saves own data, then loads and merges others' data  
```  

## ⚙️ How toUse  
### Installation Steps  
1. Clone the repository:  
   ```bash  
   git clone https:// github.co m/Yas ouimo/Mu lt-i-agent-Map ping-a nd-Sur veilla nce-U sing-Webots-B ellmir-C hegdati  
   ```
2. Ensure you have **Webot s simulator** installed.  
3. Install required dependencies (if any):  
   - Python libraries such as OpenCV, YOLOv 8, etc.  
4. Run the simulation:  
```bash  
cd <repository_path>  
webots <world_file>  
```  
Note: Specific details about dependencies and execution may require further investigation due to incomplete documentation.  

For more details, refer to the **README.md** and associated **diagrams** in the `docs/` folder.  

---  

## ❓ Citation  
No citationprovided