<!-- Original Repository Metadata
Repository: CVIDS
URL: https://github.com/z619850002/CVIDS
Stars: 23
Language: C++
Description: A Collaborative Localization and Dense Mapping Framework for Multi-agent Based Visual-inertial SLAM
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 13:15:20
-->

# CVIDIA: A Collaboration Localization and Mapping Framework (0 stars)

## 🌐 Repository Link  
https:// github.com/z561859992/CVIDS

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating for localization and mapping tasks  
- ** Evidence:** Found keywords such as "multi-agent", "collaborative", and "visual-inertIAL SLAM"

## 📘 Description  
CVIDs is a framework designed for collaborative localization and dense mapping in multi-agent systems using visual-inertially sensor fusion. The system integrates data from multiple agents to achieve robust simultaneous localization and map building (SLAM). It leverages ROS for implementation and includes support for real-time processing and communication between agents.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method / Approach  
The framework employs a combination of visual and inertial sensors to enable precise localization and environmental mapping across multiple agents. Key components include:

- **ROS-based Architecture**: Built on top of ROS-KINETIC, enabling modular development and integration with existing robotic systems.
- **Visual-Inertial Sensor Fusion**: Combines image data from cameras with inertial measurements (from IMUs) to improve accuracy and robustness.
- Collaborative Pipeline: Agents share their local maps and poses through a centralized pose graph, allowing for global consistency and joint optimization.
- Optimization Techniques: Uses CERES-SOLVER for non-linear optimization of the pose graph and trajectory estimation.

## ✅ How to use  
### Installation Steps:
1. Set up a ROS workspace (tested on Ubuntu 18.04).
2. Clone the repository into the `src` folder of your workspace:
   ```bash
   git clone https:// github .com/z621899892 /CVID
   ```
3. Install dependencies:
   - C++ compiler supporting C++ 11
   - ROS-KINETIC
   – Sophus (Lie algebra)
   – OpenCV 3.x
   — Eigen3 
   – CEREs-SOLver 

4. Build the project using:
   ```
   catkin_make
   ```

### Running the System:
1 Launch the collaborative pipeline with:
   `roslaunch cvids collaborative.launch`
   
2. This will initialize the multi-agent system and start the collaborative localization/mapping process.

## ⚙️ Citation  
No citation information was provided in the repository.